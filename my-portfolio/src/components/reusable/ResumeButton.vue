<script>
import FeatherIcon from './FeatherIcon.vue';

const RESUME_URL = '/resume-cv.pdf';

// "View Resume" button that opens the resume PDF in a popup.
export default {
	name: 'ResumeButton',
	components: { FeatherIcon },
	props: {
		buttonClass: {
			type: String,
			default:
				'font-general-medium inline-flex items-center gap-2 rounded-md bg-brand-500 px-5 py-2.5 text-white shadow-sm duration-300 hover:bg-brand-600',
		},
	},
	data: () => ({ open: false, resumeUrl: RESUME_URL }),
	watch: {
		open(isOpen) {
			document.body.style.overflow = isOpen ? 'hidden' : '';
			if (isOpen) {
				document.addEventListener('keydown', this.onKeydown);
				this.$nextTick(() => this.$refs.closeBtn?.focus());
			} else {
				document.removeEventListener('keydown', this.onKeydown);
			}
		},
	},
	beforeUnmount() {
		document.body.style.overflow = '';
		document.removeEventListener('keydown', this.onKeydown);
	},
	methods: {
		onKeydown(e) {
			if (e.key === 'Escape') this.open = false;
		},
	},
};
</script>

<template>
	<button type="button" :class="buttonClass" @click="open = true">
		View Resume <FeatherIcon name="file-text" :size="18" />
	</button>

	<Teleport to="body">
		<transition name="fade">
			<div
				v-if="open"
				class="fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-6"
				role="dialog"
				aria-modal="true"
				aria-label="Resume"
			>
				<!-- Backdrop -->
				<div
					class="absolute inset-0 bg-black bg-opacity-60"
					@click="open = false"
				></div>

				<!-- Panel -->
				<div
					class="relative flex h-full max-h-[92vh] w-full max-w-4xl flex-col overflow-hidden rounded-lg bg-secondary-light shadow-2xl dark:bg-primary-dark"
				>
					<div
						class="flex items-center justify-between gap-4 border-b border-ternary-light px-5 py-3 dark:border-ternary-dark"
					>
						<h5
							class="font-general-semibold text-lg text-primary-dark dark:text-primary-light"
						>
							Resume
						</h5>
						<div class="flex items-center gap-1">
							<a
								:href="resumeUrl"
								download
								class="rounded-md p-2 text-primary-dark hover:bg-brand-50 dark:text-primary-light dark:hover:bg-ternary-dark"
								aria-label="Download resume"
								title="Download"
							>
								<FeatherIcon name="download" :size="20" />
							</a>
							<a
								:href="resumeUrl"
								target="_blank"
								rel="noopener noreferrer"
								class="rounded-md p-2 text-primary-dark hover:bg-brand-50 dark:text-primary-light dark:hover:bg-ternary-dark"
								aria-label="Open resume in a new tab"
								title="Open in new tab"
							>
								<FeatherIcon name="external-link" :size="20" />
							</a>
							<button
								ref="closeBtn"
								type="button"
								class="rounded-md p-2 text-primary-dark hover:bg-brand-50 dark:text-primary-light dark:hover:bg-ternary-dark"
								aria-label="Close"
								title="Close"
								@click="open = false"
							>
								<FeatherIcon name="x" :size="20" />
							</button>
						</div>
					</div>

					<iframe
						:src="resumeUrl + '#view=FitH'"
						title="Resume PDF"
						class="w-full flex-1 bg-white"
					></iframe>
				</div>
			</div>
		</transition>
	</Teleport>
</template>
