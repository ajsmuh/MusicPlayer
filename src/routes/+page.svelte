
<script>
    import Sidebar from '#lib/components/Sidebar.svelte';
    import { songs } from '#lib/data/songs.js';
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

        <section class="music-section">
            <div class="section-header">
                <h2>Recently Added</h2>
                <span>{songs.length} songs</span>
            </div>

            <div class="song-grid">
                {#each songs as song}
                    <div class="song-card">
                        <img src={song.cover} alt={song.album} />
                        <h3>{song.title}</h3>
                        <p>{song.artist}</p>
                    </div>
                {/each}
            </div>
        </section>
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
</style>
