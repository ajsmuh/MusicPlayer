
<script>
    // Receives the volume, mute status and control functions.
    let { volume, isMuted, onVolumeChange, onMute } = $props();

    // Imports the volume control icons.
    import { Volume2, VolumeX } from 'lucide-svelte';
</script>

<!-- Displays the volume controls. -->
<div class="volume-control">

    <!-- Toggles between muted and unmuted audio. -->
    <button
        onclick={onMute}
        aria-label={isMuted ? 'Unmute' : 'Mute'}
    >
    {#if isMuted || volume === 0}
        <VolumeX size={22} />
    {:else}
        <Volume2 size={22} />
    {/if}
    </button>

    <!-- Allows the user to adjust the volume. -->
    <input
        type="range"
        min="0"
        max="1"
        step="0.01"
        value={isMuted ? 0 : volume}
        oninput={(event) => onVolumeChange(Number(event.currentTarget.value))}
        aria-label="Volume"
    />

</div>

<style>
    /* Aligns the volume controls horizontally. */
    .volume-control {
        display: flex;
        align-items: center;
        gap: 10px;
    }

    /* Styles the mute button. */
    button {
        background: transparent;
        border: none;
        color: white;
        font-size: 20px;
        cursor: pointer;
    }

    /* Styles the volume slider. */
    input {
        width: 100px;
        height: 4px;
        accent-color: #d7ff3f;
        cursor: pointer;
    }
</style>
