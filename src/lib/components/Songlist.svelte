<script>
    // Receives the songs, selected song ID and selection function.
    let { songs, currentSongId, onSelect = () => {} } = $props();
</script>

<section class="music-section" id="library">
    <div class="section-header">
        <div>
            <span class="section-label">YOUR COLLECTION</span>
            <h2>IN THE <span>ROTATION.</span></h2>
        </div>

        <span class="song-count">{songs.length} TRACKS ↘</span>
    </div>

    <div class="song-grid">
        {#each songs as song, i (song.id)}
            <button
            class="song-card"
            class:active={song.id === currentSongId}
            onclick={() => onSelect(song)}
            aria-label="Select {song.title} by {song.artist}"
            >
                <div class="cover-container">
                    <img src={song.cover} alt="{song.album} cover" />

                    <div class="track-number">
                        {String(i + 1).padStart(2, '0')}
                    </div>

                    <div class="play-overlay">▶</div>
                </div>

                <div class="song-info">
                    <div>
                        <h3>{song.title}</h3>
                        <p>{song.artist}</p>
                    </div>

                    <span class="song-arrow">↗</span>
                </div>
            </button>
        {/each}
    </div>
</section>

<style>
    .music-section {
        margin-top: 55px;
    }

    .section-header {
        display: flex;
        justify-content: space-between;
        align-items: end;
        margin-bottom: 25px;
    }

    .section-label {
        color: #d7ff3f;
        font-size: 10px;
        font-weight: 800;
        letter-spacing: 2px;
    }

    .section-header h2 {
        margin-top: 10px;
        font-size: clamp(24px, 3vw, 35px);
        letter-spacing: -1px;
        font-weight: 900;
    }

    .section-header h2 span {
        color: #d7ff3f;
    }

    .song-count {
        color: #888;
        font-size: 10px;
        letter-spacing: 1px;
    }

    .song-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
        gap: 25px;
    }

    .song-card {
        min-width: 0;
        width: 100%;
        padding: 0;
        border: none;
        background: transparent;
        color: inherit;
        font-family: inherit;
        text-align: left;
        cursor: pointer;
    }

    .cover-container {
        position: relative;
        overflow: hidden;
        aspect-ratio: 1;
        background: #252525;
    }

    .cover-container img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        transition: transform 0.4s;
    }

    .song-card:hover img {
        transform: scale(1.08);
    }

    .track-number {
        position: absolute;
        top: 12px;
        left: 12px;
        background: #d7ff3f;
        color: #111;
        padding: 6px 9px;
        font-size: 10px;
        font-weight: 900;
    }

    .play-overlay {
        position: absolute;
        bottom: 15px;
        right: 15px;
        width: 43px;
        height: 43px;
        background: #d7ff3f;
        color: #111;
        display: grid;
        place-items: center;
        border-radius: 50%;
        opacity: 0;
        transform: translateY(10px);
        transition: 0.2s;
    }

    .song-card:hover .play-overlay {
        opacity: 1;
        transform: translateY(0);
    }

    .song-info {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding-top: 15px;
    }

    .song-info h3 {
        font-size: 14px;
        margin-bottom: 6px;
    }

    .song-info p {
        color: #888;
        font-size: 12px;
    }

    .song-arrow {
        color: #d7ff3f;
        font-size: 20px;
    }

    .song-card:focus-visible {
        outline: 2px solid #d7ff3f;
        outline-offset: 5px;
    }

    @media (max-width: 700px) {
        .song-grid {
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 18px;
        }
    }

    /* Highlights the currently selected song cover. */
    .song-card.active .cover-container {
        outline: 2px solid #d7ff3f;
        outline-offset: 4px;
    }

    /* Highlights the title of the selected song. */
    .song-card.active h3 {
        color: #d7ff3f;
    }

    /* Keeps the play icon visible on the selected song. */
    .song-card.active .play-overlay {
        opacity: 1;
        transform: translateY(0);
    }
</style>
