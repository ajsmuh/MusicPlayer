
<aside class="sidebar">
    <div class="logo">
        <span class="logo-icon">♫</span>
        <h2>Melody</h2>
    </div>

    <nav>
        <p class="nav-title">MENU</p>

        <a href="/" class="nav-link active">
            <span>⌂</span>
            Home
        </a>

        <a href="#library" class="nav-link">
            <span>♫</span>
            My Library
        </a>

        <a href="#favorites" class="nav-link">
            <span>♡</span>
            Favorites
        </a>
    </nav>

    <div class="sidebar-bottom">
        <p>Music Player</p>
        <span>Listen to your favorite music.</span>
    </div>
</aside>

<style>
    .sidebar {
        width: 240px;
        min-height: 100vh;
        background: #171523;
        padding: 30px 20px;
        display: flex;
        flex-direction: column;
        flex-shrink: 0;
    }

    .logo {
        display: flex;
        align-items: center;
        gap: 12px;
        margin-bottom: 55px;
    }

    .logo-icon {
        color: #a78bfa;
        font-size: 32px;
    }

    .logo h2 {
        color: white;
        font-size: 23px;
    }

    .nav-title {
        color: #77738a;
        font-size: 12px;
        margin-bottom: 18px;
    }

    .nav-link {
        display: flex;
        align-items: center;
        gap: 14px;
        padding: 13px;
        margin-bottom: 8px;
        color: #aaa6bd;
        text-decoration: none;
        border-radius: 10px;
        transition: 0.2s;
    }

    .nav-link span {
        font-size: 20px;
    }

    .nav-link:hover,
    .nav-link.active {
        background: #302943;
        color: #c4b5fd;
    }

    .sidebar-bottom {
        margin-top: auto;
        display: flex;
        flex-direction: column;
        gap: 8px;
        color: white;
    }

    .sidebar-bottom span {
        color: #77738a;
        font-size: 13px;
    }

    @media (max-width: 700px) {
        .sidebar {
            width: 100%;
            min-height: auto;
            padding: 15px;
        }

        .logo {
            margin-bottom: 15px;
        }

        nav {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .nav-title,
        .sidebar-bottom {
            display: none;
        }

        .nav-link {
            margin: 0;
        }
    }
</style>


