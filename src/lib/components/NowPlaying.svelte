
<script>
    // Empfängt den aktuell ausgewählten Song.
    let { song } = $props();
</script>

<!-- Zeigt die Informationen des aktuellen Songs an. -->
{#if song}
    <div class="now-playing">

        <!-- Zeigt das Cover des Songs an. -->
        <img src={song.cover} alt={song.title} />

        <!-- Zeigt den Titel und den Künstler an. -->
        <div class="song-details">
            <h3>{song.title}</h3>
            <p>{song.artist}</p>
        </div>

    </div>
{/if}

<style>
    /* Ordnet das Cover und die Songinformationen nebeneinander an. */
    .now-playing {
        display: flex;
        align-items: center;
        gap: 15px;
    }

    /* Gestaltet das Coverbild. */
    img {
        width: 55px;
        height: 55px;
        object-fit: cover;
        border-radius: 8px;
    }

    /* Gestaltet den Songtitel. */
    h3 {
        color: white;
        font-size: 14px;
        margin: 0;
    }

    /* Gestaltet den Namen des Künstlers. */
    p {
        color: #999;
        font-size: 12px;
        margin-top: 5px;
    }
</style>
