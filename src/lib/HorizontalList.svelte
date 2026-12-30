<script lang="ts">
	import Icon from "./Icon.svelte";

	interface Props {
		title: string | undefined;
		/** Adds a toggle to the heading; the list then starts collapsed. */
		collapsible?: boolean;
		children?: import("svelte").Snippet;
	}

	let { title, collapsible = false, children }: Props = $props();

	let open = $state(false);
	let collapsed = $derived(collapsible && !open);
</script>

<div>
	{#if title && collapsible}
		<button
			class="title"
			aria-expanded={!collapsed}
			onclick={() => (open = !open)}
		>
			<Icon i="chevron" facing={collapsed ? "right" : "down"} wh={19} />
			<h2>{title}</h2>
		</button>
	{:else if title}
		<h2>{title}</h2>
	{/if}
	{#if !collapsed}
		<ul>
			{@render children?.()}
		</ul>
	{/if}
</div>

<style lang="scss">
	div {
		width: 100%;
		overflow-x: auto;
	}

	h2 {
		font-size: 30px;
		font-weight: bold;
		margin-left: 30px;
		position: sticky;
		left: 0;
	}

	button.title {
		/* Drop the global button look, keep a plain heading row. */
		all: unset;
		cursor: pointer;
		display: flex;
		align-items: center;
		gap: 10px;
		/* Space between the left edge and the chevron. */
		margin-left: 30px;
		/* Keep the heading in place while the list scrolls sideways. */
		position: sticky;
		left: 30px;
		width: fit-content;

		/* "all: unset" removes the focus ring, so add one for keyboard users. */
		&:focus-visible {
			outline: 2px solid currentColor;
		}

		/* The button already provides the left spacing. */
		h2 {
			margin-left: 0;
		}
	}

	ul {
		display: flex;
		flex-flow: row;
		gap: 10px;
		list-style: none;
		padding: 15px 30px;
		justify-content: flex-start;
	}
</style>
