<script>
import FeatherIcon from '../components/reusable/FeatherIcon.vue';
import projects from '../data/projects';

export default {
	name: 'Suara',
	components: { FeatherIcon },
	data: () => ({
		project: projects.find((p) => p.title === 'SUARA'),
		// iPhones can't make an iframe fullscreen, so the button is hidden there.
		canFullscreen: document.fullscreenEnabled,
	}),
	methods: {
		// The game is played with the keyboard, so its frame needs the focus.
		focusGame() {
			this.$refs.game.focus({ preventScroll: true });
		},
		async openFullscreen() {
			await this.$refs.game.requestFullscreen();
			this.focusGame();
		},
	},
};
</script>

<template>
	<section class="container mx-auto pt-10 sm:pt-14">
		<router-link
			:to="{ path: '/projects', query: { category: project.category } }"
			class="font-general-medium inline-flex items-center gap-2 text-brand-500 dark:text-brand-300 hover:underline"
		>
			<FeatherIcon name="arrow-left" :size="16" />
			Back to projects
		</router-link>

		<h1
			class="font-general-semibold text-2xl sm:text-5xl font-semibold mt-6 text-ternary-dark dark:text-ternary-light"
		>
			{{ project.title }}
		</h1>
		<p
			class="font-general-regular max-w-2xl mx-auto mt-4 sm:text-lg text-ternary-dark dark:text-ternary-light opacity-80"
		>
			{{ project.description }}
		</p>

		<!-- The game draws at 3:2; the width limit keeps all of it on screen. -->
		<div class="mx-auto mt-8 max-w-[120vh]">
			<iframe
				ref="game"
				:src="project.url"
				:title="`${project.title} game`"
				allow="autoplay; fullscreen"
				class="block w-full aspect-[3/2] rounded-xl shadow-lg bg-black"
				@load="focusGame"
			></iframe>
			<div
				class="font-general-medium flex flex-wrap justify-center gap-x-8 gap-y-3 mt-5 text-brand-500 dark:text-brand-300"
			>
				<button
					v-if="canFullscreen"
					type="button"
					class="inline-flex items-center gap-2 hover:underline"
					@click="openFullscreen"
				>
					<FeatherIcon name="maximize" :size="16" />
					Full screen
				</button>
				<a
					:href="project.url"
					target="_blank"
					rel="noopener noreferrer"
					class="inline-flex items-center gap-2 hover:underline"
				>
					<FeatherIcon name="external-link" :size="16" />
					Open in new tab
				</a>
			</div>
		</div>
	</section>
</template>
