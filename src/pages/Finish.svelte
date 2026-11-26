<script lang="ts">
    import {
        Button,
        HeliumLogo,
        IconArrowLeft,
        IconCheck,
        Spinner,
    } from "@imput/helium-prism";
    import { s } from "../lib/strings";
    import {
        setPref,
        openNewTab,
        importProfile,
        importableProfiles,
    } from "../lib/browser";
    import {
        currentPage,
        previousPage,
        importOpenTabs,
        previouslyImportedProfiles,
    } from "../lib/onboarding-flow";

    let working = $state(false);

    // The other browsers' windows open in front of this one, which then moves
    // on to the new tab page behind them.
    const importOpenTabsNow = () => {
        if (!$importOpenTabs) {
            return Promise.resolve();
        }

        return Promise.allSettled(
            $importableProfiles
                .filter(profile => profile.openTabs
                    && $previouslyImportedProfiles.has(profile.id))
                .map(profile => importProfile(profile.index, {
                    openTabs: true,
                }))
        );
    }

    const done = async () => {
        working = true;
        await importOpenTabsNow();
        await setPref('completed_onboarding', true);
        openNewTab();
    }

    const visible = $derived($currentPage === "Finish");
</script>

<div
    id="finish-page"
    class="onboarding-page"
    class:visible
>
    <div id="finish-page-container">
        <div id="finish-top">
            <div id="finish-logo-text">
                <div id="finish-logo">
                    <HeliumLogo height="64px" />
                </div>
                <div id="finish-text">
                    <h1>{s.finish.title}</h1>
                    <p>{s.finish.body}</p>
                </div>
            </div>
            <div class="action-buttons">
                <Button disabled={working} onclick={previousPage}>
                    <IconArrowLeft />
                    {s.button.back}
                </Button>
                <Button disabled={working} primary onclick={done}>
                    {#if working}
                        <Spinner size={18} />
                    {:else}
                        <IconCheck />
                    {/if}
                    {s.button.letsGo}
                </Button>
            </div>
        </div>
    </div>
</div>

<style>
    #finish-page {
        --page-in-delay: 0.15s;
    }

    #finish-top,
    #finish-text,
    #finish-logo-text {
        display: flex;
        flex-direction: column;
    }

    #finish-page-container {
        max-width: 500px;
    }

    #finish-top,
    #finish-logo-text {
        height: 100%;
        gap: 32px;
        justify-content: center;
        align-items: center;
    }

    #finish-logo-text,
    #finish-text {
        gap: 16px
    }

    #finish-logo {
        display: flex;
        align-items: center;
    }

    #finish-text p {
        font-size: 20px;
    }
</style>
