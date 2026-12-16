
<script>
    // Imports the playback control icons.
    import { Shuffle, SkipBack, Play, Pause, SkipForward, Repeat } from 'lucide-svelte';

    // Receives the playback states and control functions.
    let {
        isPlaying,
        isShuffle,
        isRepeat,
        onPlayPause,
        onNext,
        onPrevious,
        onShuffle,
        onRepeat
    } = $props();
</script>

<!-- Displays the music player controls. -->
<div class="player-controls">

    <!-- Enables or disables shuffle mode. -->
    <button
        class="mode-button"
        class:active={isShuffle}
        onclick={onShuffle}
        aria-label="Shuffle"
        aria-pressed={isShuffle}
    >
        <Shuffle size={20} />
    </button>

    <!-- Plays the previous song. -->
    <button onclick={onPrevious} aria-label="Previous song">
        <SkipBack size={24} />
    </button>

    <!-- Switches between play and pause. -->
    <button
        class="play-button"
        onclick={onPlayPause}
        aria-label={isPlaying ? 'Pause' : 'Play'}
    >
        {#if isPlaying}
            <Pause size={28} />
        {:else}
            <Play size={28} />
        {/if}
    </button>

    <!-- Plays the next song. -->
    <button onclick={onNext} aria-label="Next song">
        <SkipForward size={24} />
    </button>

    <!-- Enables or disables repeat mode. -->
    <button
        class="mode-button"
        class:active={isRepeat}
        onclick={onRepeat}
        aria-label="Repeat"
        aria-pressed={isRepeat}
    >
        <Repeat size={20} />
    </button>

</div>

<style>
    /* Arranges the playback controls horizontally. */
    .player-controls {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 25px;
    }

    /* Styles the general control buttons. */
    button {
        display: grid;
        place-items: center;
        background: transparent;
        border: none;
        color: #a7a7a7;
        padding: 0;
        cursor: pointer;
        transition: 0.2s;
    }

    /* Changes the icon color on hover. */
    button:hover {
        color: white;
    }

    /* Styles the central play and pause button. */
    .play-button {
        width: 50px;
        height: 50px;
        border-radius: 50%;
        background: #d7ff3f;
        color: #111;
    }

    /* Enlarges the play button on hover. */
    .play-button:hover {
        transform: scale(1.08);
        color: #111;
    }

    /* Positions the shuffle and repeat buttons. */
    .mode-button {
        position: relative;
    }

    /* Highlights active modes without a background. */
    .mode-button.active {
        color: #d7ff3f;
        background: transparent;
    }

    /* Displays a small dot underneath active icons. */
    .mode-button.active::after {
        content: '';
        position: absolute;
        bottom: -6px;
        left: 50%;
        transform: translateX(-50%);
        width: 4px;
        height: 4px;
        border-radius: 50%;
        background: #d7ff3f;
    }
</style>
