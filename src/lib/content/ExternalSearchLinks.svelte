<script lang="ts">
	import tooltip from "@/lib/actions/tooltip.js";
	import Icon from "@/lib/Icon.svelte";
	import { store } from "@/store.svelte";

	interface Props {
		title?: string;
		releaseDate?: string;
		imdbId?: string;
	}

	let { title, releaseDate, imdbId }: Props = $props();

	// JustWatch localizes the path of its search page.
	const justWatchPaths: Record<string, string> = {
		DE: "de/Suche",
		AT: "at/Suche",
		CH: "ch/Suche",
		GB: "uk/search",
		US: "us/search",
	};

	const links = $derived.by(() => {
		const name = encodeURIComponent(title ?? "");
		const year = releaseDate ? new Date(releaseDate).getUTCFullYear() : "";
		const nameAndYear = encodeURIComponent(`${title ?? ""} ${year}`.trim());
		const justWatchPath =
			justWatchPaths[store.userSettings?.country ?? ""] ?? "us/search";

		return [
			{
				label: imdbId ? "Open on IMDb" : "Search IMDb",
				host: "www.imdb.com",
				url: imdbId
					? `https://www.imdb.com/title/${imdbId}/`
					: `https://www.imdb.com/find/?q=${nameAndYear}`,
			},
			{
				label: "Search YouTube",
				host: "www.youtube.com",
				url: `https://www.youtube.com/results?search_query=${nameAndYear}+trailer`,
			},
			{
				label: "Search JustWatch",
				host: "www.justwatch.com",
				url: `https://www.justwatch.com/${justWatchPath}?q=${name}`,
			},
			{
				label: "Search Google",
				host: "www.google.com",
				url: `https://www.google.com/search?q=${nameAndYear}`,
			},
		];
	});
</script>

{#if title}
	<div class="external-links">
		{#each links as link (link.host)}
			<a
				href={link.url}
				target="_blank"
				rel="external noopener noreferrer"
				aria-label={link.label}
				use:tooltip={{ text: link.label, pos: "bot" }}
			>
				{#if link.host === "www.imdb.com"}
					<!-- IMDb does not serve its favicon reliably to other sites. -->
					<Icon i="imdb" wh={20} />
				{:else}
					<img
						src={`https://${link.host}/favicon.ico`}
						alt=""
						width="20"
						height="20"
						referrerpolicy="no-referrer"
					/>
				{/if}
			</a>
		{/each}
	</div>
{/if}

<style lang="scss">
	/* The row of icons: side by side, wrapping on narrow screens. */
	.external-links {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		margin-top: 10px;
	}

	/* Each link is a square click target with the icon centered in it. */
	a {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 36px;
		height: 36px;
		border-radius: 8px;
		color: black;
		/* Light background so that dark icons stay visible on the backdrop. */
		background-color: rgba(255, 255, 255, 0.85);

		/* Visual feedback for mouse and keyboard users. */
		&:hover,
		&:focus-visible {
			background-color: white;
		}
	}
</style>
