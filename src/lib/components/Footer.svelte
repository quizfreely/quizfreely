<script>
  import { slide } from "svelte/transition";
  import IconCodeberg from "$lib/icons/Codeberg.svelte";
  import IconGitHub from "$lib/icons/GitHub.svelte";
  import HeartIcon from "$lib/icons/Heart.svelte";
  import DiscordIcon from "$lib/icons/Discord.svelte";
  import MatrixIcon from "$lib/icons/Matrix.svelte";
</script>

<svg transition:slide={{ duration: 400 }} viewBox="0 0 1440 120" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style="width:100%;height:auto;display:block;margin-top:0;padding-top:2rem;min-height:60px;max-height:120px;"><path fill="var(--bg-0)" d="M0,30.8 C80.0,36.6 320.0,69.0 480.0,65.2 C640.0,61.5 800.0,12.7 960.0,8.3 C1120.0,3.9 1360.0,33.8 1440.0,38.9 L1440,120 L0,120 Z"/></svg>
<footer
  class="background-bg0"
  transition:slide={{ duration: 400 }}
  style="border: none; margin: 0px; padding-top: 3rem; padding-bottom: 8rem;"
>
  <h2>Quizfreely</h2>
  <p style="max-width: 24rem; margin-left: auto; margin-right: auto;">
    Quizfreely is a free and open-source non-profit
    project made by <a href="https://ehan.dev" class="with-underline">Ehan A</a> and contributors
  </p>
  <div class="flex center compact-gap">
    <a href="https://codeberg.org/quizfreely/quizfreely" class="button faint">
      <IconCodeberg />
      Codeberg
    </a>
    <a href="https://github.com/quizfreely/quizfreely" class="button faint">
      <IconGitHub />
      GitHub
    </a>
    <a
      href="https://hcb.hackclub.com/donations/start/quizfreely"
      class="button faint love qzfr-love-faint"
      style="margin-left: 0.2rem;"
    >
      <HeartIcon></HeartIcon> Donate
    </a>
  </div>
  <div
    class="grid list"
    style="text-align: start; padding: 2rem; margin-top: 2rem;"
  >
    <div>
      <p class="fg0">About</p>
      <div
        class="flex col compact-gap"
        style="width:fit-content; margin-top: 0.6rem;"
      >
        <a href="/?landing-page">Landing Page</a>
        <a href="/compare/quizlet">Quizfreely vs Quizlet</a>
        <!-- <a href="/about">About Quizfreely</a> -->
        <a href="/changelog">Changelog</a>
      </div>
      <p class="fg0">Resources</p>
      <div
        class="flex col compact-gap"
        style="width:fit-content; margin-top: 0.6rem;"
      >
        <a href="/privacy">Privacy Policy</a>
        <a href="/terms">Terms of Service</a>
        <a href="https://hcb.hackclub.com/quizfreely">Transparent Finances (HCB)</a>
      </div>
    </div>
    <div>
      <p class="fg0">Features</p>
      <div
        class="flex col compact-gap"
        style="width:fit-content; margin-top: 0.6rem;"
      >
        <a href="/import/quizlet">
            Import From Quizlet
        </a>
        <a href="/import/scholarsome">
            Import From Scholarsome
        </a>
        <a href="/import">
            All Import Options
        </a>
      </div>
    </div>
    <div>
      <p class="fg0">Development</p>
      <div
        class="flex col compact-gap"
        style="width:fit-content; margin-top: 0.6rem;"
      >
        <a href="https://codeberg.org/quizfreely/quizfreely"
          >Source Code (Codeberg)</a
        >
        <a href="https://github.com/quizfreely/quizfreely"
          >Source Code (GitHub)</a
        >
        <a href="https://docs.quizfreely.org">Documentation</a>
      </div>
      <p class="fg0">Community</p>
      <div
        class="flex col"
        style="gap: 0.5rem; width: fit-content; margin-top: 0.6rem;"
      >
        <!-- <a href="https://quizfreely.org/discord">Discord</a> -->
        <!-- <a href="https://github.com/quizfreely/quizfreely/discussions"> -->
        <!--     GitHub Discussions -->
        <!-- </a> -->
        <!-- <a href="https://matrix.to/#/#quizfreely-space:matrix.org"> -->
        <!--     Matrix -->
        <!-- </a> -->
        <a href="https://quizfreely.org/discord"
            class="button alt text fg1"
            style="justify-content: start; flex-wrap: nowrap; padding: 0.6rem 1.2rem;"
        >
            <DiscordIcon /> Discord
        </a>
        <a href="https://github.com/quizfreely/quizfreely/discussions"
            class="button alt text fg1"
            style="justify-content: start; flex-wrap: nowrap; padding: 0.6rem 1.2rem;"
        >
            <IconGitHub /> GitHub Discussions
        </a>
        <a href="https://matrix.to/#/#quizfreely-space:matrix.org"
            class="button alt text fg1"
            style="justify-content: start; flex-wrap: nowrap; padding: 0.6rem 1.2rem;"
        >
            <MatrixIcon /> Matrix
        </a>
      </div>
    </div>
  </div>
  <div style="text-align: start; padding: 0px 2rem;">
    <p>
      v2.3.1 · <a href="/changelog/v2.0.0">New Features</a>
    </p>
    <p class="fg0" style="font-size: 0.9rem;">
      © 2022-2026 Ehan Ahamed and contributors
      <span class="line">Licensed under AGPL-3.0</span>
    </p>
    <p class="fg0" style="font-size: 0.9rem;">
      Quizfreely is fiscally sponsored by The Hack Foundation,
      <span class="optional-line-500px"
        >a 501(c)(3) nonprofit (EIN: 81-2908499)</span
      >
    </p>
  </div>
</footer>
