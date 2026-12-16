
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

    <!-- Erstellt die Steuerung des Musikplayers. -->
    <div class="player-controls">
    <!-- Enables or disables shuffle mode. -->
    <button
        class:active={isShuffle}
        onclick={onShuffle}
        aria-label="Shuffle"
        aria-pressed={isShuffle}
    >
        🔀
    </button>

    <!-- Spielt den vorherigen Song ab. -->
    <button onclick={onPrevious} aria-label="Previous song">
        ⏮
    </button>

    <!-- Wechselt zwischen Wiedergabe und Pause. -->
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

    <!-- Spielt den nächsten Song ab. -->
    <button onclick={onNext} aria-label="Next song">
        ⏭
    </button>
    <!-- Enables or disables repeat mode. -->
    <button
        class:active={isRepeat}
        onclick={onRepeat}
        aria-label="Repeat"
        aria-pressed={isRepeat}
    >
        🔁
    </button>

</div>

<style>
    /* Ordnet die Steuerelemente nebeneinander an. */
    .player-controls {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 25px;
    }

    /* Gestaltet die allgemeinen Buttons. */
    button {
        background: transparent;
        border: none;
        color: white;
        font-size: 22px;
        cursor: pointer;
        transition: 0.2s;
    }

    /* Ändert die Farbe beim Darüberfahren. */
    button:hover {
        color: #d7ff3f;
    }

    /* Gestaltet den zentralen Play/Pause-Button. */
    .play-button {
        width: 50px;
        height: 50px;
        border-radius: 50%;
        background: #d7ff3f;
        color: #111;
        display: grid;
        place-items: center;
    }

    /* Vergrößert den Play/Pause-Button beim Hover. */
    .play-button:hover {
        transform: scale(1.08);
        color: #111
    }

    /* Highlights enabled shuffle and repeat modes. */
    button.active {
        background: #d7ff3f;
        color: #111;
        border-radius: 6px;
    }
</style>    
