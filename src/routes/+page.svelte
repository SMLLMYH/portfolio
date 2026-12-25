<script lang="ts">
	import person from '$lib/person.png';
	import geda from '$lib/geda.jpg';
	import chewata from '$lib/chewata.jpg';
	import fact from '$lib/fact.jpg';
	import vici from '$lib/vici.jpg';

	import svelteIcon from '$lib/svelte.svg?raw';
	import javascriptIcon from 'boxicons/svg/logos/bxl-javascript.svg?raw';
	import typescriptIcon from 'boxicons/svg/logos/bxl-typescript.svg?raw';
	import pythonIcon from 'boxicons/svg/logos/bxl-python.svg?raw';
	import javaIcon from 'boxicons/svg/logos/bxl-java.svg?raw';
	import htmlIcon from 'boxicons/svg/logos/bxl-html5.svg?raw';
	import githubIcon from 'boxicons/svg/logos/bxl-github.svg?raw';
	import instagramIcon from 'boxicons/svg/logos/bxl-instagram.svg?raw';
	import telegramIcon from 'boxicons/svg/logos/bxl-telegram.svg?raw';

	const telegram = 'https://t.me/smllmy';
	const github = 'https://github.com/SMLLMYH';

	const projects = [
		{
			name: 'Geda Store',
			image: geda,
			text: 'One of the biggest clothes shopping platforms in Ethiopia, where you can buy any clothes from casual to cultural.',
			link: github
		},
		{
			name: 'Chewata',
			image: chewata,
			text: 'An online platform where you can find and play different types of games while enjoying your time.',
			link: `${github}/Chewata`
		},
		{
			name: 'Fun Facts',
			image: fact,
			text: 'The place where you find unlimited random facts from all over the world.',
			link: github
		},
		{
			name: 'VICI Movies',
			image: vici,
			text: 'A free online movie streaming website with a variety of movies and series.',
			link: github,
			status: 'In progress'
		}
	];

	const languages = [
		{
			name: 'JavaScript',
			icon: javascriptIcon,
			color: '#f7df1e',
			dark: true,
			link: 'https://developer.mozilla.org/en-US/docs/Web/JavaScript'
		},
		{
			name: 'TypeScript',
			icon: typescriptIcon,
			color: '#3178c6',
			link: 'https://www.typescriptlang.org'
		},
		{ name: 'Python', icon: pythonIcon, color: '#306998', link: 'https://www.python.org' },
		{ name: 'Java', icon: javaIcon, color: '#b8451f', link: 'https://dev.java' },
		{ name: 'SvelteKit', icon: svelteIcon, color: '#d83400', link: 'https://svelte.dev' },
		{
			name: 'HTML',
			icon: htmlIcon,
			color: '#c93f18',
			link: 'https://developer.mozilla.org/en-US/docs/Web/HTML'
		}
	];

	const socials = [
		{ name: 'Telegram', icon: telegramIcon, link: telegram },
		{ name: 'GitHub', icon: githubIcon, link: github },
		{ name: 'Instagram', icon: instagramIcon, link: 'https://www.instagram.com' }
	];

	const year = new Date().getFullYear();
</script>

<svelte:head>
	<title>Samuel A. Haile | Web Developer</title>
	<meta
		name="description"
		content="Portfolio of Samuel Alemayehu Haile, a web developer based in Adama, Ethiopia."
	/>
</svelte:head>

<section class="hero">
	<div class="hero-inner">
		<div class="intro">
			<p class="hello">Hello 👋 I'm</p>
			<h1>Samuel A. Haile</h1>
			<div class="roles">
				<div>
					<p>Web developer</p>
					<p>Frontend developer</p>
				</div>
			</div>
			<div class="actions">
				<a class="button" href="#projects">See my projects</a>
				<a class="button quiet" href={telegram} target="_blank">Message me</a>
			</div>
		</div>
		<div class="portrait">
			<img src={person} alt="Samuel A. Haile" width="392" height="392" />
		</div>
	</div>
	<div class="weave"></div>
</section>

<section class="block" id="projects">
	<h2>Projects</h2>
	<ul class="projects">
		{#each projects as project}
			<li>
				<a href={project.link} target="_blank">
					<div class="shot"><img src={project.image} alt="" loading="lazy" /></div>
					<div class="title">
						<h3>{project.name}</h3>
						{#if project.status}<span>{project.status}</span>{/if}
					</div>
					<p>{project.text}</p>
				</a>
			</li>
		{/each}
	</ul>
</section>

<section class="languages-wrap" id="languages">
	<div class="block">
		<h2>Languages</h2>
		<ul class="languages">
			{#each languages as language}
				<li>
					<a
						href={language.link}
						target="_blank"
						style:--brand={language.color}
						style:--on-brand={language.dark ? 'var(--ink)' : '#fff'}
					>
						{@html language.icon}
						{language.name}
					</a>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="block about" id="about">
	<h2>About</h2>
	<div>
		<p class="lead">
			My name is Samuel Alemayehu Haile and I live in Adama, Nazret. I've worked on so many projects
			that I've lost count, so if you need anything you can contact me anytime. Kalas!
		</p>
		<dl>
			<div>
				<dt>Based in</dt>
				<dd>Adama, Ethiopia</dd>
			</div>
			<div>
				<dt>Field</dt>
				<dd>Software engineering, Adama Science and Technology University (ASTU)</dd>
			</div>
		</dl>
	</div>
</section>

<footer id="contact">
	<div class="weave"></div>
	<div class="footer-inner">
		<h2>Need something built?</h2>
		<a class="button" href={telegram} target="_blank">Message me on Telegram</a>
		<div class="base">
			<p>&copy; {year} Samuel A. Haile. All rights reserved. Design by X</p>
			<ul>
				{#each socials as social}
					<li>
						<a href={social.link} target="_blank" aria-label={social.name}>{@html social.icon}</a>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</footer>

<style>
	ul {
		margin: 0;
		padding: 0;
		list-style: none;
	}

	h2 {
		font-size: clamp(2.5rem, 5vw, 4.5rem);
		font-weight: 700;
	}

	.weave {
		height: 40px;
		background: var(--weave) center / 64px 40px repeat-x;
	}

	.block {
		width: var(--page);
		margin: 0 auto;
		padding: clamp(4.5rem, 9vw, 8.5rem) 0;
	}

	/* hero */
	.hero {
		background: var(--main);
		color: var(--paper);
	}

	.hero-inner {
		display: grid;
		grid-template-columns: minmax(0, 1fr) auto;
		align-items: center;
		gap: clamp(2rem, 5vw, 6rem);
		width: var(--page);
		min-height: min(100vh - 4.75rem - 40px, 54rem);
		margin: 0 auto;
		padding: 2.5rem 0 4rem;
	}

	.hello {
		font-size: clamp(1.15rem, 1.8vw, 1.6rem);
	}

	h1 {
		margin: 0.6rem 0 1.4rem;
		font-size: clamp(3.4rem, 11vw, 11.5rem);
		font-weight: 800;
		line-height: 0.9;
		letter-spacing: -0.035em;
	}

	.roles {
		height: 1.3em;
		overflow: hidden;
		color: var(--accent);
		font-family: var(--display);
		font-size: clamp(1.5rem, 2.8vw, 2.6rem);
		font-weight: 600;
		letter-spacing: -0.02em;
		line-height: 1.3;
	}

	.roles > div {
		animation: roles 7s cubic-bezier(0.7, 0, 0.2, 1) infinite;
	}

	@keyframes roles {
		0%,
		42% {
			transform: translateY(0);
		}
		50%,
		92% {
			transform: translateY(-50%);
		}
	}

	.actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.9rem;
		margin-top: 2.4rem;
	}

	.portrait {
		position: relative;
		display: flex;
		align-items: flex-end;
		/* never taller than the first screen */
		width: clamp(17rem, min(34vw, (100vh - 14rem) * 0.875), 33rem);
		aspect-ratio: 7 / 8;
		padding-left: 40px;
		border-radius: 1rem;
		background:
			var(--weave-y) left top / 40px 64px repeat-y,
			var(--accent);
		overflow: hidden;
	}

	.portrait img {
		width: 100%;
		height: auto;
	}

	/* projects */
	.projects {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: clamp(2.5rem, 5vw, 4.5rem) clamp(1.5rem, 3vw, 3rem);
		margin-top: clamp(2rem, 4vw, 3.5rem);
	}

	.projects a {
		display: block;
		text-decoration: none;
	}

	.shot {
		overflow: hidden;
		aspect-ratio: 16 / 10;
		border-radius: 1rem;
		background: var(--line);
	}

	.shot img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		transition: transform 0.6s cubic-bezier(0.2, 0.7, 0.2, 1);
	}

	.projects a:hover img {
		transform: scale(1.05);
	}

	.title {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.5rem 0.9rem;
		margin: 1.3rem 0 0.5rem;
	}

	.title h3 {
		font-size: clamp(1.5rem, 2.2vw, 2rem);
		font-weight: 700;
		text-decoration: underline 3px transparent;
		text-underline-offset: 0.2em;
		transition: text-decoration-color 0.2s;
	}

	.projects a:hover h3 {
		text-decoration-color: var(--accent);
	}

	.title span {
		padding: 0.15rem 0.6rem;
		border-radius: 0.4rem;
		background: var(--pop);
		color: #fff;
		font-size: 0.875rem;
		font-weight: 600;
	}

	.projects p {
		max-width: 34rem;
		color: var(--muted);
	}

	/* languages */
	.languages-wrap {
		background: #fff;
	}

	.languages {
		display: grid;
		grid-template-columns: repeat(6, minmax(0, 1fr));
		gap: 1rem;
		margin-top: clamp(2rem, 4vw, 3.5rem);
	}

	.languages a {
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		gap: 2.5rem;
		padding: 1.25rem;
		border-radius: 1rem;
		background: var(--paper);
		font-family: var(--display);
		font-size: 1.25rem;
		font-weight: 600;
		letter-spacing: -0.02em;
		text-decoration: none;
		transition:
			background-color 0.25s,
			color 0.25s;
	}

	.languages a:hover,
	.languages a:focus-visible {
		background: var(--brand);
		color: var(--on-brand);
	}

	.languages :global(svg) {
		width: 3.25rem;
		height: 3.25rem;
		margin-left: -0.3rem;
		fill: var(--brand);
		transition: fill 0.25s;
	}

	.languages a:hover :global(svg),
	.languages a:focus-visible :global(svg) {
		fill: currentColor;
	}

	/* about */
	.about {
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 2fr);
		gap: 2rem;
	}

	.lead {
		max-width: 32em;
		font-size: clamp(1.3rem, 2.1vw, 1.9rem);
		line-height: 1.45;
		text-wrap: pretty;
	}

	dl {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 2rem;
		margin: 3rem 0 0;
		padding-top: 1.5rem;
		border-top: 2px solid var(--ink);
	}

	dt {
		color: var(--muted);
	}

	dd {
		margin: 0.2rem 0 0;
		font-weight: 600;
	}

	/* contact */
	footer {
		background: var(--main);
		color: var(--paper);
	}

	.footer-inner {
		width: var(--page);
		margin: 0 auto;
		padding: clamp(4rem, 8vw, 7.5rem) 0 2rem;
	}

	footer h2 {
		margin-bottom: 2rem;
		font-size: clamp(2.8rem, 7.5vw, 7rem);
	}

	.base {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 1rem 2rem;
		margin-top: clamp(4rem, 8vw, 7rem);
		padding-top: 1.5rem;
		border-top: 1px solid rgba(255, 255, 255, 0.25);
		font-size: 0.95rem;
	}

	.base ul {
		display: flex;
		gap: 0.5rem;
		margin-right: -0.6rem;
	}

	.base ul a {
		display: block;
		padding: 0.6rem;
		transition: color 0.2s;
	}

	.base ul a:hover {
		color: var(--accent);
	}

	.base :global(svg) {
		display: block;
		width: 1.75rem;
		height: 1.75rem;
		fill: currentColor;
	}

	@media (max-width: 1000px) {
		.languages {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}
	}

	@media (max-width: 760px) {
		.hero-inner {
			grid-template-columns: minmax(0, 1fr);
			gap: 3rem;
			padding: 2rem 0 3rem;
		}

		h1 {
			font-size: clamp(3.4rem, 19vw, 6.5rem);
		}

		.portrait {
			width: 100%;
			max-width: 26rem;
			aspect-ratio: 1;
		}

		.projects,
		.about,
		dl {
			grid-template-columns: minmax(0, 1fr);
		}
	}

	@media (max-width: 480px) {
		.languages {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.roles > div {
			animation: none;
		}

		.shot img {
			transition: none;
		}
	}
</style>
