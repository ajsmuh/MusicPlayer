
<script>
    // Receives the current playback time, duration and seek function.
    let { currentTime, duration, onSeek } = $props();

    // Formats seconds into minutes and seconds.
    function formatTime(time) {
        if (!Number.isFinite(time)) return '0:00';

        const minutes = Math.floor(time / 60);
        const seconds = Math.floor(time % 60);

        return `${minutes}:${String(seconds).padStart(2, '0')}`;
    }
</script>

<!-- Displays the playback progress of the current song. -->
<div class="progress-container">

    <!-- Displays the current playback time. -->
    <span>{formatTime(currentTime)}</span>

  <!-- Allows the user to jump to a specific playback position. -->
    <input
        type="range"
        min="0"
        max={Number.isFinite(duration) ? duration : 0}
        value={currentTime}
        step="0.1"
        oninput={(event) => onSeek(Number(event.currentTarget.value))}
        disabled={!Number.isFinite(duration) || duration <= 0}
        aria-label="Playback progress"
    />

    <!-- Displays the total duration of the song. -->
    <span>{formatTime(duration)}</span>

</div>

<style>
    /* Aligns the time labels and progress bar horizontally. */
    .progress-container {
        display: flex;
        align-items: center;
        gap: 12px;
        width: 100%;
    }

    /* Styles the time labels. */
    span {
        color: #999;
        font-size: 12px;
    }

    /* Styles the progress bar. */
    input {
        flex: 1;
        min-width: 0;
        height: 4px;
        accent-color: #d7ff3f;
        cursor: pointer;
    }
</style>
