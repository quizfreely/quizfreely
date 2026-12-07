<script>
    import { TraceMap, originalPositionFor, sourceContentFor } from "@jridgewell/trace-mapping";
    import IconCheckmark from "$lib/icons/Checkmark.svelte";

    let mapStackTraceInput = "";
    let showErr = $state(false);
    let errMsg = $state("error");
    let errDetails = $state("");
    let showRes = $state(false);
    let srcFile = $state("");
    let srcLine = $state("");
    let srcCol = $state("");
    let loading = $state(false);

    async function mapStackTrace() {
        showRes = false;
        showErr = false;
        errMsg = "";
        errDetails = "";
        if (mapStackTraceInput == null || mapStackTraceInput?.length == 0) {
            showErr = true;
            errMsg = "Input is empty"
            return;
        }
        const inputSplit = mapStackTraceInput.split(":");
        if (inputSplit.length < 3 || inputSplit[0].length == 0 || inputSplit[1].length == 0 || inputSplit[2].length == 0) {
            showErr = true;
            errMsg = "Input does not have url/line/column separated by colons (:)"
            return;
        }
        let file = inputSplit[0];
        let line = inputSplit[1];
        let col = inputSplit[2];
        if (inputSplit.length > 3) {
            file = inputSplit.slice(0, -2).join(":");
            const position = inputSplit.slice(-2);
            line = position[0];
            col = position[1];
        }
        line = Number(line);
        col = Number(col);
        if (
            !Number.isInteger(line) || line < 1 ||
            !Number.isInteger(col) || col < 1
        ) {
            showErr = true;
            errMsg = "Input line/column need to be integers greater than 0"
            return;
        }
        let rawSourceMap;
        loading = true;
        try {
            const rawResp = await fetch(`${file}.map`);
            if (!rawResp.ok) {
                throw new Error(`HTTP Status: ${rawResp.status}`);
            }
            rawSourceMap = await rawResp.text();
        } catch (err) {
            console.error("Failed to load sourcemap", err);
            showErr = true;
            errMsg = "Failed to load sourcemap"
            errDetails = err.toString();
            loading = false;
            return;
        }
        try {
            const tracer = new TraceMap(rawSourceMap, `${file}.map`)
            const result = originalPositionFor(tracer, {
                line: line, /* 1-based everywhere */
                column: col - 1, /* 1-based input, 0-based arg */
            });
            srcFile = result.source;
            srcLine = result.line;
            srcCol = result.column;
            if (srcFile == null && srcLine == null && srcCol == null) {
                throw new Error("No Match (InvalidOriginalMapping)")
            }
            showRes = true;
            loading = false;
        } catch (err) {
            console.error("Failed to map original position", err);
            showErr = true;
            errMsg = "Failed to map original position"
            errDetails = err.toString();
            loading = false;
            return;
        }
    }
</script>
<style>
    .font-mono,
    code.font-mono,
    input[type="text"].font-mono,
    .font-mono::placeholder,
    input[type="text"].font-mono::placeholder {
        font-family: 'SFMono-Regular', 'Cascadia Code', 'Cascadia Mono', 'Consolas', 'Menlo', 'Ubuntu Mono', 'JetBrains Mono', 'Fira Code', 'DejaVu Sans Mono', 'Menlo', 'Roboto Mono', 'Droid Sans Mono', 'Liberation Mono', 'Lucida Console', 'Courier New', 'Courier', monospace;
    }
</style>
<svelte:head>
  <title>Debugging Settings | Quizfreely</title>
</svelte:head>
<div class="box">
    <h4>Map Stack Trace</h4>
    <p class="fg0" style="max-width: 30rem;">Trace a line and column from a production stack trace back to the original source file and position</p>
    <p>Paste url with line and column</p>
    <div style="margin-top: 0.4rem;">
        <input type="text" class="font-mono" placeholder="https://quizfreely.org/abcDEF.js:12:34" bind:value={mapStackTraceInput} style="width: 100%; max-width: 30rem; --main: var(--extra); --main-alt: var(--extra-alt);" />
    </div>
    <div style="margin-top: 0.6rem;">
        <button class="extra" onclick={mapStackTrace}>
            {#if loading}
                <div class="spinner semi-trans size-1.2rem"></div> Loading
            {:else}
                <IconCheckmark /> Submit
            {/if}
        </button>
    </div>
    {#if showErr}
        <div class="box ohno">
            {errMsg}
            {#if errDetails?.length > 0}
                <div
                    class="text fg1"
                    style="width: 100%; white-space: pre-wrap;"
                >{errDetails}</div>
            {/if}
        </div>
    {/if}
    {#if showRes}
        <p class="fg0" style="margin-top: 2rem;">Original source:</p>
        <div style="margin-top: 0.4rem;">
            <code class="font-mono">{srcFile}:{srcLine}:{srcCol}</code>
        </div>
    {/if}
</div>
