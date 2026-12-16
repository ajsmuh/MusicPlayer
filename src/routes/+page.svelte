

<script>
    import Sidebar from '#lib/components/Sidebar.svelte';
    import SongList from '#lib/components/SongList.svelte';
    import PlayerControls from '#lib/components/PlayerControls.svelte';
    import { songs } from '#lib/data/songs.js';
    // Importiert die Komponente für den aktuellen Song.
    import NowPlaying from '#lib/components/NowPlaying.svelte';
    // Imports the playback progress bar.
    import ProgressBar from '#lib/components/ProgressBar.svelte';
    // Imports the volume control component.
    import VolumeControl from '#lib/components/VolumeControl.svelte';

    // Stores the current playback time in seconds.
    let currentTime = $state(0);

    // Stores the total duration of the current song.
    let duration = $state(0);

    // Stores the IDs of favourite songs.
    let favourites = $state([]);

    // Returns all songs marked as favourites.
    let favouriteSongs = $derived(
        songs.filter(song => favourites.includes(song.id))
    );

   // Changes the playback position of the audio.
    function seek(time) {
        if (audio && Number.isFinite(audio.duration)) {
            audio.currentTime = time;
            currentTime = audio.currentTime;
        }
    }

    // Speichert den Index des aktuell ausgewählten Songs.
    let currentIndex = $state(0);

    // Speichert den aktuellen Song.
    let currentSong = $derived(songs[currentIndex]);

    // Speichert, ob gerade Musik abgespielt wird.
    let isPlaying = $state(false);

    // Stores whether shuffle mode is enabled.
    let isShuffle = $state(false);

    // Stores whether repeat mode is enabled.
    let isRepeat = $state(false);

    // Enables or disables shuffle mode.
    function toggleShuffle() {
        isShuffle = !isShuffle;
    }

    // Enables or disables repeat mode.
    function toggleRepeat() {
        isRepeat = !isRepeat;
    }

    // Adds or removes a song from the favourites.
    function toggleFavourite(song) {
        if (favourites.includes(song.id)) {
            // Removes the song if it is already a favourite.
            favourites = favourites.filter(id => id !== song.id);
        } else {
            // Adds the song to the favourites.
            favourites = [...favourites, song.id];
        }
    }

    // Speichert das HTML-Audio-Element.
    let audio;

    // Spielt den ausgewählten Song ab.
    async function selectSong(song) {
        currentIndex = songs.findIndex(s => s.id === song.id);

        // Setzt die Audiodatei des ausgewählten Songs.
        audio.src = song.src;

        // Startet die Wiedergabe.
        await audio.play();
    }

    // Wechselt zwischen Wiedergabe und Pause.
    async function togglePlay() {
        if (audio.paused) {
            await audio.play();
        } else {
            audio.pause();
        }
    }

    // Plays the next song depending on the shuffle mode.
    function nextSong() {
        let nextIndex;

        if (isShuffle && songs.length > 1) {
            // Selects a random song different from the current song.
            do {
                nextIndex = Math.floor(Math.random() * songs.length);
            } while (nextIndex === currentIndex);
        } else {
            // Selects the next song in the list.
            nextIndex = (currentIndex + 1) % songs.length;
        }

        selectSong(songs[nextIndex]);
    }

    // Spielt den vorherigen Song ab.
    function previousSong() {
        let previousIndex =
            (currentIndex - 1 + songs.length) % songs.length;

        selectSong(songs[previousIndex]);
    }

    // Stores the current volume.
    let volume = $state(1);

    // Stores whether the audio is muted.
        let isMuted = $state(false);

    // Changes the audio volume.
    function changeVolume(value) {
        volume = value;
        audio.volume = value;
        audio.muted = false;
        isMuted = false;
    }

    // Toggles between muted and unmuted audio.
    function toggleMute() {
        isMuted = !isMuted;
        audio.muted = isMuted;
    }
</script>


<div class="app-container">
    <Sidebar />

    <main class="main-content">
        <header class="top-bar">
            <div>
                <p class="welcome">WELCOME BACK</p>
                <h1>Discover Music</h1>
            </div>

            <div class="user-avatar">A</div>
        </header>

        <section class="hero">
            <div class="hero-text">
                <p>YOUR MUSIC, YOUR MOMENT</p>
                <h2>Feel the music.</h2>
                <span>Discover your favorite songs and enjoy every moment.</span>
            </div>
        </section>

       <!-- Displays the songs and their favourite states. -->
    <SongList
        songs={songs}
        currentSongId={currentSong.id} 
        {favourites}
        onSelect={selectSong}
        onFavourite={toggleFavourite}
    />

        <!-- Handles audio playback and synchronizes playback information. -->
        <audio
            bind:this={audio}
            bind:currentTime={currentTime}
            bind:duration={duration}
            src={songs[0].src}
            preload="metadata"
            onplay={() => isPlaying = true}
            onpause={() => isPlaying = false}
            onended={nextSong}
            loop={isRepeat}
        ></audio>


<!-- Displays the current song and playback controls. -->
<div class="player-bar">

    <!-- Displays the current song information. -->
    <NowPlaying song={currentSong} />

    <!-- Groups the playback controls and progress bar. -->
    <div class="player-center">

        <PlayerControls
        {isPlaying}
        {isShuffle}
        {isRepeat}
        onPlayPause={togglePlay}
        onNext={nextSong}
        onPrevious={previousSong}
        onShuffle={toggleShuffle}
        onRepeat={toggleRepeat}
    />

        <ProgressBar
            {currentTime}
            {duration}
            onSeek={seek}
        />

    </div>

    <!-- Displays the volume controls. -->
    <VolumeControl
        {volume}
        {isMuted}
        onVolumeChange={changeVolume}
        onMute={toggleMute}
    />

</div>
</main>
</div>

<style>
    .app-container {
        display: flex;
        min-height: 100vh;
    }

    .main-content {
        flex: 1;
        padding: 35px;
        min-width: 0;
    }

    .top-bar {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 35px;
    }

    .welcome {
        color: #a78bfa;
        font-size: 12px;
        letter-spacing: 2px;
        margin-bottom: 8px;
    }

    h1 {
        font-size: 30px;
    }

    .user-avatar {
        width: 42px;
        height: 42px;
        border-radius: 50%;
        background: #a78bfa;
        color: #171523;
        display: grid;
        place-items: center;
        font-weight: bold;
    }

    .hero {
        background: linear-gradient(120deg, #483477, #252039);
        border-radius: 20px;
        padding: 55px 40px;
        margin-bottom: 40px;
    }

    .hero-text p {
        color: #c4b5fd;
        font-size: 12px;
        letter-spacing: 2px;
        margin-bottom: 15px;
    }

    .hero-text h2 {
        color: white;
        font-size: 38px;
        margin-bottom: 12px;
    }

    .hero-text span {
        color: #d5cfe7;
        font-size: 14px;
    }

    .section-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 22px;
    }

    .section-header span {
        color: #aaa6bd;
        font-size: 13px;
    }

    .song-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
        gap: 22px;
    }

    .song-card {
        background: #171523;
        padding: 15px;
        border-radius: 14px;
        transition: 0.2s;
    }

    .song-card:hover {
        transform: translateY(-5px);
        background: #252039;
    }

    .song-card img {
        width: 100%;
        aspect-ratio: 1;
        object-fit: cover;
        border-radius: 10px;
        margin-bottom: 13px;
    }

    .song-card h3 {
        color: white;
        font-size: 15px;
        margin-bottom: 6px;
    }

    .song-card p {
        color: #aaa6bd;
        font-size: 13px;
    }

    @media (max-width: 700px) {
        .app-container {
            flex-direction: column;
        }

        .main-content {
            padding: 20px;
        }

        .hero {
            padding: 35px 22px;
        }

        .hero-text h2 {
            font-size: 29px;
        }
    }

   
    /* Positions the music player at the bottom of the screen. */
    .player-bar {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        background: #171717;
        border-top: 1px solid #333;
        padding: 20px;
        z-index: 100;
        display: flex;
        align-items: center;
        justify-content: space-between;
    }

    /* Arranges the controls above the progress bar. */
    .player-center {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 12px;
        width: 40%;
    }

    /* Prevents the player bar from covering the song cards. */
    .main-content {
        padding-bottom: 150px;
    }

    /* Adjusts the player layout for smaller screens. */
    @media (max-width: 700px) {
        .player-bar {
            flex-direction: column;
            gap: 15px;
            padding: 15px;
        }

        .player-center {
            width: 100%;
        }

        .main-content {
            padding-bottom: 260px;
        }
    }

</style>
