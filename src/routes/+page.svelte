<script>
    let { data } = $props();
    import QuizfreelyLogo from "$lib/svg/QuizfreelyLogo.svelte";
    import NewFeature from "$lib/changelog/v2.0.0.svelte";
    import SparklesIcon from "$lib/icons/Sparkles.svelte";
    import HeartIcon from "$lib/icons/Heart.svelte";
    import IconCodeberg from "$lib/icons/Codeberg.svelte";
    import IconGitHub from "$lib/icons/GitHub.svelte";
    import NoIcon from "$lib/icons/No.svelte";
    import CheckmarkIcon from "$lib/icons/Checkmark.svelte";
    import InfinityIcon from "$lib/icons/Infinity.svelte";

    /* we don't know the user's locale when we're in SSR,
    using `undefined` instead of specifying 'en-US' would use the environment default,
    but that would be en-US on the server and then whatever the user's locale is in the client,
    which would result in mismatching UI if you load the page initially (with SSR) or navigate to it afterwords client-side,
    so for now, we just use en-US, since for numbers it's already pretty international-friendly
    (with 'compact' & 'short', it gives us numbers like 123K, 1.2M, etc) */
    const numFmt = new Intl.NumberFormat("en-US");
</script>

<svelte:head>
    <title>Quizfreely: Free Open-Source Studying Tool</title>
    <meta name="description" content="Quizfreely is a free and open-source learning app with flashcards, practice tests, and more tools to help you study." />
    <meta name="robots" content="index, follow" />
    <link rel="canonical" href="https://quizfreely.org" />
</svelte:head>

<div class="grid intro" style="margin-bottom: 0px; padding-bottom: 0px; border:none">
    <div class="logotype">
        <div class="logo">
            <QuizfreelyLogo></QuizfreelyLogo>
        </div>
        <div>
            <p class="h3">Quizfreely</p>
        </div>
    </div>
    <div class="content">
        <h1 class="h2" style="max-width: 36rem; margin: auto">
            A studying tool that's <span class="extra">actually free</span>
        </h1>
        <p style="max-width: 28rem; margin: auto; margin-top: 1rem">
            Quizfreely is a free and open-source learning app with flashcards, practice tests, matching activities, and no ads!
        </p>
        <div class="flex center">
            <a href="/sign-up" class="button large">Get Started</a>
            <a href="/explore" class="button large alt">Explore</a>
        </div>
    </div>
</div>
<svg viewBox="0 0 1440 140" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="width:100%;height:auto;display:block"><path fill="color-mix(in srgb, var(--main) 10%, var(--extra-bg))" d="M0,54.0 C80.0,52.7 320.0,40.0 480.0,45.9 C640.0,51.8 800.0,92.5 960.0,89.3 C1120.0,86.0 1360.0,36.8 1440.0,26.4 L1440,140 L0,140 Z"/><path fill="var(--extra-bg)" d="M0,117.1 C80.0,119.5 320.0,138.0 480.0,131.6 C640.0,125.2 800.0,86.0 960.0,78.7 C1120.0,71.5 1360.0,86.8 1440.0,88.4 L1440,140 L0,140 Z"/></svg>
<div class="grid page extra" style="padding-top: 2rem;">
    <div class="content">
        <div class="grid list grid-list-but-different">
            <div class="box" style="display: flex; gap: 0.4rem; align-items: center;">
                <InfinityIcon></InfinityIcon> Unlimited Free Practice Tests
            </div>
            <div class="box" style="display: flex; gap: 0.4rem; align-items: center;">
                <NoIcon></NoIcon> No Ads
            </div>
            <div class="box" style="display: flex; gap: 0.4rem; align-items: center;">
                <CheckmarkIcon></CheckmarkIcon> Free and Open-Source
            </div>
            <div class="box" style="display: flex; gap: 0.4rem; align-items: center;">
                <NoIcon></NoIcon> No Paid Subscriptions
            </div>
        </div>
        <div style="margin-top: 3rem;">
            <h2 class="h3">It's <span class="extra">actually free</span></h2>
            <p style="max-width: 40rem;">
                Quizfreely has unlimited free practice tests, unlike other flashcard websites/studying apps. Quizfreely is open-source and non-profit, and there are no ads and no paid subscriptions.
            </p>
        </div>
        <div style="margin-top: 4rem;">
            <h2 class="h3" style="max-width: 40rem;"><span class="extra">Advanced features</span> to improve your studying</h2>
            <p style="max-width: 40rem;">
                Quizfreely measures detailed progress for each term/flashcard and calculates the pairs of terms and definitions that are confused with each other the most. Quizfreely also finds the most frequently selected incorrect answer choices and uses them to make answer choices reflect the questions users miss.
            </p>
        </div>
    </div>
</div>
<svg viewBox="0 0 1440 140" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="width:100%;height:auto;display:block;margin-top:0;background-color:var(--extra-bg);"><path fill="color-mix(in srgb, var(--extra) 10%, var(--extra-bg))" d="M0,35.3 C60.0,35.5 240.0,30.3 360.0,36.0 C480.0,41.7 600.0,63.6 720.0,69.5 C840.0,75.5 960.0,77.1 1080.0,71.9 C1200.0,66.7 1380.0,44.1 1440.0,38.5 L1440,140 L0,140 Z"/><path fill="var(--bg-1)" d="M0,101.7 C60.0,104.7 240.0,123.3 360.0,119.7 C480.0,116.0 600.0,76.9 720.0,79.8 C840.0,82.8 960.0,134.4 1080.0,137.5 C1200.0,140.6 1380.0,104.9 1440.0,98.4 L1440,140 L0,140 Z"/></svg>
<div class="grid page" style="margin-top: 2rem;">
    <div class="content">
        <div class="flex center">
            <h2 class="h4 center" style="opacity: 0.9; max-width: 30rem;">Thousands of free resources made by other students and teachers</h2>
        </div>
        <div class="flex center" style="gap: 2rem;">
            <div class="flex" style="flex-direction: column; gap: 0.2rem;">
                <span style="font-size: 2.2rem;">{numFmt.format(data.totalCount)}</span>
                <div class="text fg0">
                    studyset{data.totalCount === 1 ? "" : "s"}
                </div>
            </div>
            <div class="flex" style="flex-direction: column; gap: 0.2rem;">
                <span style="font-size: 2.2rem;">{numFmt.format(data.totalTermCount)}</span>
                <div class="text fg0">
                    term{data.totalTermCount === 1 ? "" : "s"}
                </div>
            </div>
        </div>
    </div>
</div>
<svg viewBox="0 0 1440 120" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="width:100%;height:auto;display:block"><path fill="var(--bg-0)" d="M0,30.8 C80.0,36.6 320.0,69.0 480.0,65.2 C640.0,61.5 800.0,12.7 960.0,8.3 C1120.0,3.9 1360.0,33.8 1440.0,38.9 L1440,120 L0,120 Z"/></svg>
<div class="grid page background-bg0" style="margin-top: 0; padding-top: 1rem; padding-bottom: 0px;">
    <div class="content">
        <div>
            <h2 class="h3">Quizfreely is <span class="love">non-profit</span></h2>
            <p>
                Quizfreely is a non-profit project with <a href="https://hcb.hackclub.com/quizfreely" class="link-love with-underline">transparent finances</a>.
                <span class="optional-line-600px">Quizfreely is fiscally sponsored by <a class="link-love with-underline" href="https://the.hackfoundation.org">The Hack Foundation</a>, a <span style="white-space: nowrap;">501(c)(3)</span> nonprofit.</span>
            </p>
            <div class="flex">
                <a class="button large alt love qzfr-love-alt" href="https://hcb.hackclub.com/donations/start/quizfreely">
                    <HeartIcon></HeartIcon>
                    Donate
                </a>
            </div>
        </div>
        <div style="margin-top: 3rem;">
            <h2 class="h3">Fully <span class="love">open-source</span></h2>
            <p style="max-width: 36rem;">
                Quizfreely is released under the AGPL-3.0 license. The frontend web app, backend API, <a href="https://docs.quizfreely.org" class="link-love with-underline">documentation</a>, and all of Quizfreely's software is open-source on Codeberg and GitHub.
            </p>
            <div class="flex compact-gap">
                <a class="button large faint" href="https://codeberg.org/quizfreely/quizfreely">
                    <IconCodeberg></IconCodeberg>
                    Codeberg
                </a>
                <a class="button large faint" href="https://github.com/quizfreely/quizfreely">
                    <IconGitHub></IconGitHub>
                    GitHub
                </a>
            </div>
        </div>
    </div>
</div>
<!-- <svg viewBox="0 0 1440 140" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="width:100%;height:auto;display:block;margin-top:0;background-color:var(--bg-0);padding-top:1rem;"><path fill="var(--bg-1)" d="M0,35.3 C60.0,35.5 240.0,30.3 360.0,36.0 C480.0,41.7 600.0,63.6 720.0,69.5 C840.0,75.5 960.0,77.1 1080.0,71.9 C1200.0,66.7 1380.0,44.1 1440.0,38.5 L1440,140 L0,140 Z"/></svg> -->
<svg viewBox="0 0 1440 140" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="width:100%;height:auto;display:block;margin-top:0;background-color:var(--bg-0);padding-top:1rem;"><path fill="color-mix(in srgb, var(--love) 10%, var(--bg-0))" d="M0,63.6 C60.0,67.7 240.0,97.5 360.0,88.1 C480.0,78.7 600.0,18.4 720.0,7.3 C840.0,-3.9 960.0,16.6 1080.0,21.0 C1200.0,25.5 1380.0,31.7 1440.0,33.8 L1440,140 L0,140 Z"/><path fill="var(--bg-1)" d="M0,126.7 C60.0,117.0 240.0,73.0 360.0,68.8 C480.0,64.7 600.0,99.4 720.0,101.7 C840.0,104.1 960.0,85.3 1080.0,83.1 C1200.0,80.8 1380.0,87.5 1440.0,88.3 L1440,140 L0,140 Z"/></svg>
<div class="grid page" style="margin-top: 2rem;">
    <div class="content">
        <h2 class="h4" style="opacity: 0.9;">Constantly updated with new features</h2>
        <div class="flex" style="align-items: center; gap: 0.2rem;">
            <SparklesIcon class="text fg0" width="1.2rem" height="1.2rem" />
            <p class="fg0">New Features</p>
        </div>
        <div class="flex">
            <NewFeature boxStyle="padding-right: 3rem;" />
        </div>
    </div>
</div>

<style>
    .grid-list-but-different,
    .grid.list.grid-list-but-different {
        grid-template-columns: 1fr 1fr 1fr 1fr;
    }
    @media only screen and (max-width: 1500px) {
        .grid-list-but-different,
        .grid.list.grid-list-but-different {
            grid-template-columns: 1fr 1fr;
        }
    }
    @media only screen and (max-width: 800px) {
        .grid-list-but-different,
        .grid.list.grid-list-but-different {
            grid-template-columns: 1fr;
        }
    }
    .button.large:hover,
    button.large:hover,
    .button.large:focus,
    button.large:focus {
        transform: scale(1.1);
        transition-duration: 0.1s;
        transition-timing-function: ease-out;
        transition-property: all;
    }
</style>
