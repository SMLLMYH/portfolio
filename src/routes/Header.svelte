<script>
	import logo from '$lib/sammy.svg';

	let menuOpen = false;
	const closeMenu = () => (menuOpen = false);
</script>

<svelte:window on:keydown={(e) => e.key === 'Escape' && closeMenu()} />

<header>
	<nav aria-label="Main">
		<a href="/" class="logo"><img src={logo} alt="" width="40" height="40" />Sammy</a>

		<button
			type="button"
			aria-label="Menu"
			aria-expanded={menuOpen}
			aria-controls="main-menu"
			on:click={() => (menuOpen = !menuOpen)}
		>
			<svg viewBox="0 0 24 24" width="28" height="28" aria-hidden="true">
				<path
					d={menuOpen ? 'M5 5l14 14M19 5L5 19' : 'M3 8h18M3 16h18'}
					stroke="currentColor"
					stroke-width="2.2"
					stroke-linecap="round"
				/>
			</svg>
		</button>

		<!-- svelte-ignore a11y-click-events-have-key-events a11y-no-noninteractive-element-interactions -->
		<ul id="main-menu" class:open={menuOpen} on:click={closeMenu}>
			<li><a href="#projects">Projects</a></li>
			<li><a href="#languages">Languages</a></li>
			<li><a href="#about">About</a></li>
			<li><a href="#contact">Contact</a></li>
		</ul>
	</nav>
</header>

<style>
	header {
		position: sticky;
		top: 0;
		z-index: 10;
		background: var(--main);
		color: var(--paper);
	}

	nav {
		display: flex;
		align-items: center;
		justify-content: space-between;
		width: var(--page);
		height: 4.75rem;
		margin: 0 auto;
	}

	.logo {
		display: flex;
		align-items: center;
		gap: 0.35rem;
		font-family: var(--display);
		font-size: 1.35rem;
		font-weight: 700;
		letter-spacing: -0.02em;
		text-decoration: none;
	}

	/* the logo file is black; flip it for the dark background */
	.logo img {
		filter: invert(1);
	}

	ul {
		display: flex;
		gap: 2.25rem;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	li a {
		padding: 0.5rem 0;
		font-weight: 500;
		text-decoration: underline 2px transparent;
		text-underline-offset: 0.45em;
		transition: text-decoration-color 0.2s;
	}

	li a:hover {
		text-decoration-color: var(--accent);
	}

	button {
		display: none;
		padding: 0.5rem;
		margin-right: -0.5rem;
		border: 0;
		background: none;
		color: inherit;
		cursor: pointer;
	}

	button svg {
		display: block;
	}

	@media (max-width: 760px) {
		button {
			display: block;
		}

		ul {
			display: none;
			position: absolute;
			inset: 100% 0 auto;
			flex-direction: column;
			gap: 0;
			padding: 0.5rem 0 1.5rem;
			background: var(--main);
			box-shadow: 0 1.5rem 2rem rgba(0, 0, 0, 0.3);
		}

		ul.open {
			display: flex;
		}

		li a {
			display: block;
			width: var(--page);
			margin: 0 auto;
			padding: 0.8rem 0;
			font-family: var(--display);
			font-size: 1.6rem;
			font-weight: 600;
		}
	}
</style>
