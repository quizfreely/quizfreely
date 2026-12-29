<script>
    import { idbApiLayer } from "$lib/idb-api-layer";
    import CheckmarkIcon from "$lib/icons/Checkmark.svelte";
    import XMarkIcon from "$lib/icons/CloseXMark.svelte";
    import EyeIcon from "$lib/icons/Eye.svelte";
    import EyeSlashIcon from "$lib/icons/EyeSlash.svelte";
    let { term, answerWith, viewOnly, showAccuracy, answerUpdateCallback, showCorrectAnswer, answeredString: initAnsweredString, userMarkedCorrect: initUserMarkedCorrect, userMarkedCorrectChangeCallback, questionId: initQuestionId } = $props();
    let manuallyMarkedCorrect = $state(initUserMarkedCorrect ?? false);

    let questionId = initQuestionId;
    export function setQuestionId(id) {
        questionId = id;
    }
    export function getQuestion() {
        if (answer == "") {
            console.log("Possibly Unanswered FRQ")
        }
        return {
            id: questionId,
            frq: {
                term: {
                    id: term.id,
                    term: term.term,
                    def: term.def
                },
                answerWith: answerWith,
                correct: manuallyMarkedCorrect || (answerWith == "DEF" ?
                    term.def.trim().toLowerCase() == answer.trim().toLowerCase() :
                    term.term.trim().toLowerCase() == answer.trim().toLowerCase()
                ),
                userMarkedCorrect: manuallyMarkedCorrect,
                answeredString: answer,
            }
        }
    }
    export function isAnswered() {
        return answer != "";
    }
    let answer = $state(initAnsweredString ?? "");

    async function updateQForManualMarkedCorrect() {
        if (questionId == null) {
            console.error("updateQForManualMarkedCorrect: questionId is null")
            return false;
        }
        const intendedManuallyMarkedCorrect = !manuallyMarkedCorrect;
        const intendedCorrect = intendedManuallyMarkedCorrect || (answerWith == "DEF" ?
            term.def.trim().toLowerCase() == answer.trim().toLowerCase() :
            term.term.trim().toLowerCase() == answer.trim().toLowerCase()
        );
        // UUIDs have dashes/hyphens. cloud uses UUIDs, local uses sequential ids.
        if ((""+questionId).includes("-")) {
            try {
                const raw = await fetch("/api/graphql", {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify({
                        query: `mutation userMarkedCorrectChangeFRQ($id: ID!, $c: Boolean!, $umc: Boolean) {
    updatePracticeTestQuestion(id: $id, correct: $c, userMarkedCorrect: $umc) { id }
}`,
                        variables: {
                            id: questionId,
                            c: intendedCorrect,
                            umc: intendedManuallyMarkedCorrect
                        }
                    })
                });
                const resp = await raw.json();
                return resp?.data?.updatePracticeTestQuestion?.id != null
            } catch (err) {
                console.error("Error in userMarkedCorrectChangeFRQ gql req:", err)
                return false;
            }
        } else {
            try {
                const res = await idbApiLayer.updatePracticeTestQuestion(questionId, intendedCorrect, intendedManuallyMarkedCorrect);
                console.log(`called idbApiLayer.updatePracticeTestQuestion(${questionId}, ${intendedCorrect}, ${intendedManuallyMarkedCorrect}), result:`, res);
                return res?.id != null;
            } catch (err) {
                console.error("Error from FRQ idbApiLayer updatePracticeTestQuesetion:", err);
                return false;
            }
        }
    }
</script>
<div>
    <p class="fg0">Type the { answerWith == "DEF" ? "definition" : "term"}</p>
    <p class="h4" style="white-space: pre-wrap; margin-bottom: 0px;">{ answerWith == "DEF" ?
        term.term : term.def
    }</p>
    {#if showCorrectAnswer}
    <p class="fg0">You entered:</p>
    {/if}
    <div class="flex" style="align-content: center; align-items: center; {showCorrectAnswer ? "margin-top: 0.4rem;" : ""}">
        <input type="text" placeholder="{answerWith == "DEF" ?
            "Definition" : "Term"
        }" bind:value={answer} style="min-width: 16rem; field-sizing: content;" class="{showAccuracy ? (
            getQuestion().frq.correct ?
                "yay" : "ohno"
        ) : ""}" disabled={viewOnly} oninput={answerUpdateCallback}>
        {#if showAccuracy && getQuestion().frq.correct}
            <span class="yay"><CheckmarkIcon width="1.6rem" height="1.6rem"></CheckmarkIcon></span>
        {:else if showAccuracy}
            <span class="ohno"><XMarkIcon width="1.6rem" height="1.6rem"></XMarkIcon></span>
        {/if}
    </div>
    {#if showAccuracy && showCorrectAnswer}
        <p class="fg0">Correct { answerWith == "DEF" ? "definition" : "term"}:</p>
        <p class={(answerWith == "DEF" ? term.def : term.term)?.length < 20 ? "h4" : ""} style="white-space: pre-wrap; margin-bottom: 0px; margin-top: 0.2rem;">{ answerWith == "DEF" ?
            term.def : term.term
        }</p>
    {/if}
    {#if showAccuracy && showCorrectAnswer}
        <div>
        <button class="alt text fg0" onclick={() => {
            showCorrectAnswer = false;
        }}><EyeSlashIcon /> Hide Correct Answer</button>
        </div>
    {:else if showAccuracy && (manuallyMarkedCorrect || !getQuestion().frq.correct)}
        <div>
        <button class="alt text fg0" onclick={() => {
            showCorrectAnswer = true;
        }}><EyeIcon /> Show Correct Answer</button>
        </div>
    {/if}
    {#if showAccuracy && manuallyMarkedCorrect}
        <div class="flex" style="align-items: center;">
            <p class="fg0">Manually marked correct</p>
            <button class="warn alt" onclick={async () => {
                if (await updateQForManualMarkedCorrect() === false) {
                    console.error("error undoing manual correct marking on FRQ");
                    alert("oops, it kind of didn't work. check your internet and everything");
                } else {
                    manuallyMarkedCorrect = false;
                    userMarkedCorrectChangeCallback?.();
                }
            }}>Undo?</button>
        </div>
    {:else if showAccuracy && showCorrectAnswer && !getQuestion().frq.correct}
        <button class="warn alt" onclick={async () => {
            if (await updateQForManualMarkedCorrect() === false) {
                console.error("error manually marking FRQ correct");
                alert("oops, it kind of didn't work. check your internet and everything");
            } else {
                manuallyMarkedCorrect = true;
                userMarkedCorrectChangeCallback?.();
            }
        }}>Manually mark as correct?</button>
    {/if}
</div>
