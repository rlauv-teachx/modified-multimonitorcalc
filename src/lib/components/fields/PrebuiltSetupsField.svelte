<script lang="ts">
	import MultiSelect, { type ObjectOption } from 'svelte-multiselect';
	import { ShortCode } from '$lib/utils/enums';
	import { id } from '$lib/stores/SetupStore';
	import communitySubmissions, {
		submissionTagOptions,
		type CommunitySubmission,
		type SubmissionTag,
	} from '$lib/utils/communitySubmissions';

	const parseIdFromSearch = (searchString: string) =>
		new URLSearchParams(searchString).get(ShortCode.SETUP_ID);

	const idToSubmissionMap = communitySubmissions.reduce<Record<string, CommunitySubmission>>(
		(acc, submission) => {
			const parsedId = parseIdFromSearch(submission.query);
			if (parsedId) {
				acc[parsedId] = submission;
			}
			return acc;
		},
		{},
	);

	const tagLabelMap = submissionTagOptions.reduce<Record<string, string>>((acc, tag) => {
		acc[tag.value] = tag.label;
		return acc;
	}, {});

const tagOptions: ObjectOption[] = submissionTagOptions.map((tag) => ({
	label: tag.label,
	value: tag.value,
	description: tag.description,
}));

const monitorCountCache = new Map<string, number | null>();

const getMonitorCount = (query: string): number | null => {
	if (monitorCountCache.has(query)) {
		return monitorCountCache.get(query) ?? null;
	}

	const params = new URLSearchParams(query);
	const numParam = params.get('num');
	if (numParam) {
		const parsedNum = parseInt(numParam, 10);
		if (!Number.isNaN(parsedNum)) {
			monitorCountCache.set(query, parsedNum);
			return parsedNum;
		}
	}

	const dimensionKeys = [...params.keys()].filter((key) => /^d\d+$/.test(key));
	if (dimensionKeys.length) {
		monitorCountCache.set(query, dimensionKeys.length);
		return dimensionKeys.length;
	}

	monitorCountCache.set(query, null);
	return null;
};

const formatMonitorCount = (count: ReturnType<typeof getMonitorCount>) =>
	count === null ? 'Monitor count unavailable' : `${count} monitor${count === 1 ? '' : 's'}`;

let selectedTags: ObjectOption[] = [];
let expandedSubmissionId: string | null | undefined = undefined;
let expandedSubmission: CommunitySubmission | null = null;
let derivedExpandedQuery: string | null = null;

const navigateToSubmission = (query: string) => {
	const selectedSetupId = parseIdFromSearch(query);
	if (selectedSetupId && $id !== selectedSetupId && idToSubmissionMap[selectedSetupId]) {
		window.location.href = `${location.origin}${location.pathname}?${query}`;
	}
};

const clearTags = () => {
	selectedTags = [];
	expandedSubmissionId = null;
};

	const isSubmissionTag = (value: unknown): value is SubmissionTag =>
		typeof value === 'string' && Object.prototype.hasOwnProperty.call(tagLabelMap, value);

	$: activeTagValues = selectedTags
		.map((tag) => tag.value)
		.filter((value): value is SubmissionTag => isSubmissionTag(value));

	$: filteredSubmissions =
		activeTagValues.length === 0
			? communitySubmissions
			: communitySubmissions.filter((submission) =>
					activeTagValues.every((tag) => submission.tags.includes(tag)),
			  );

	$: selectedSubmissionValue = (() => {
		const currentSubmission = $id ? idToSubmissionMap[$id] : undefined;
		if (!currentSubmission) return '';
		return filteredSubmissions.some((submission) => submission.query === currentSubmission.query)
			? currentSubmission.query
			: '';
	})();

$: if (
	expandedSubmissionId &&
	!filteredSubmissions.some((submission) => submission.query === expandedSubmissionId)
) {
	expandedSubmissionId = null;
}

$: derivedExpandedQuery =
	expandedSubmissionId === undefined ? selectedSubmissionValue || null : expandedSubmissionId;

$: expandedSubmission =
	derivedExpandedQuery && filteredSubmissions.length
		? filteredSubmissions.find((submission) => submission.query === derivedExpandedQuery) ?? null
		: null;

const showSetupDetails = (submission: CommunitySubmission) => {
	expandedSubmissionId = submission.query;
};

const showAllSubmissions = () => {
	expandedSubmissionId = null;
};
</script>

<section class="prebuilt-field">
	<div class="tag-filter-container">
		<label class="tag-filter-label" for="tag-filter">Search by tags</label>
		<div class="tag-filter">
			<MultiSelect
				id="tag-filter"
				placeholder="Select tags (e.g. widescreen, curved)"
				bind:selected={selectedTags}
				options={tagOptions}
			/>
		</div>
		{#if selectedTags.length}
			<button class="clear-tags" type="button" on:click={clearTags}>
				Clear {selectedTags.length === 1 ? 'tag' : 'tags'}
			</button>
		{/if}
	</div>

	<p class="match-count">
		{filteredSubmissions.length} submission{filteredSubmissions.length === 1 ? '' : 's'} match
	</p>

	{#if filteredSubmissions.length === 0}
		<p class="no-results">No community submissions match those tags yet.</p>
	{:else if expandedSubmission}
		<article class="submission-card expanded" aria-live="polite">
			<div class="card-header">
				<h3>{expandedSubmission.name}</h3>
				<p class="monitor-count">{formatMonitorCount(getMonitorCount(expandedSubmission.query))}</p>
			</div>
			<div class="card-tags">
				<p class="card-subtitle">Tags</p>
				<ul class="tag-list" aria-label="Tags for {expandedSubmission.name}">
					{#each expandedSubmission.tags as tag}
						<li class="tag-pill">{tagLabelMap[tag]}</li>
					{/each}
				</ul>
			</div>
			<div class="expanded-actions">
				<button class="ghost-button" type="button" on:click={showAllSubmissions}>
					Back to results
				</button>
				<button
					class="primary-button"
					type="button"
					on:click={() => navigateToSubmission(expandedSubmission.query)}
				>
					Load this setup
				</button>
			</div>
		</article>
	{:else}
		<div class="submission-grid" role="list">
			{#each filteredSubmissions as submission (submission.query)}
				<button
					class="submission-card"
					role="listitem"
					type="button"
					on:click={() => showSetupDetails(submission)}
				>
					<div class="card-header">
						<h3>{submission.name}</h3>
						<p class="monitor-count">{formatMonitorCount(getMonitorCount(submission.query))}</p>
					</div>
					<div class="card-tags">
						<p class="card-subtitle">Tags</p>
						<ul class="tag-list" aria-label="Tags for {submission.name}">
							{#each submission.tags as tag}
								<li class="tag-pill">{tagLabelMap[tag]}</li>
							{/each}
						</ul>
					</div>
				</button>
			{/each}
		</div>
	{/if}
</section>

<style>
	.prebuilt-field {
		margin: 1.5rem auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		padding: 0 1rem;
		gap: 0.5rem;
	}

	.tag-filter-container {
		width: clamp(300px, 640px, 100%);
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		align-items: stretch;
	}

	.tag-filter-label {
		font-size: 0.85rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		color: var(--text-muted, #8f8f8f);
	}

	:global(.tag-filter .multiselect) {
		width: 100%;
		--sms-bg: var(--tag-field-bg, rgba(63, 81, 181, 0.08));
		--sms-border: 1px solid var(--tag-field-border, rgba(63, 81, 181, 0.35));
		--sms-focus-border: 1px solid var(--tag-field-border-active, rgba(63, 81, 181, 0.75));
		--sms-active-color: #5563de;
		--sms-placeholder-color: rgba(85, 99, 222, 0.6);
		--sms-selected-bg: rgba(85, 99, 222, 0.12);
		--sms-selected-text-color: #ffffff;
		--sms-remove-btn-hover-bg: rgba(255, 255, 255, 0.2);
		--sms-remove-btn-hover-color: #f6f7ff;
		--sms-options-bg: var(--tag-options-bg, #11152b);
		--sms-options-shadow: 0 12px 30px rgba(20, 20, 50, 0.25);
		--sms-options-border: 1px solid rgba(16, 24, 40, 0.08);
		--sms-options-border-radius: 0.65rem;
		--sms-options-scroll-margin: 120px;
		--sms-max-width: 100%;
		--tag-text-strong: #f5f6ff;
	}

	:global(.tag-filter .multiselect ul.selected > li) {
		background: linear-gradient(135deg, rgba(85, 99, 222, 0.16), rgba(85, 99, 222, 0.08));
		border: 1px solid rgba(85, 99, 222, 0.2);
		color: var(--sms-selected-text-color);
		font-weight: 600;
	}

	:global(.tag-filter .multiselect ul.options > li) {
		font-weight: 500;
		color: var(--tag-text-strong, #f5f6ff);
	}

	:global(.tag-filter .multiselect ul.options > li.active) {
		background: rgba(255, 255, 255, 0.12);
		color: #ffffff;
	}

	:global(.tag-filter .multiselect ul.options > li.selected) {
		background: rgba(85, 99, 222, 0.4);
		color: #ffffff;
	}

	.clear-tags {
		align-self: flex-end;
		background: none;
		border: none;
		color: var(--accent, #3f51b5);
		cursor: pointer;
		font-size: 0.8rem;
		text-decoration: underline;
		padding: 0.1rem 0;
	}

	.match-count {
		font-size: 0.9rem;
		color: var(--text-muted, #8f8f8f);
	}

	.submission-grid {
		width: 100%;
		max-width: 1150px;
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 1rem;
	}

	.submission-card {
		background: var(--card-bg, rgba(17, 21, 43, 0.8));
		border: 1px solid var(--card-border, rgba(255, 255, 255, 0.1));
		border-radius: 1rem;
		padding: 1.25rem;
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 0.85rem;
		cursor: pointer;
		text-align: left;
		color: inherit;
		transition: transform 150ms ease, border-color 150ms ease, box-shadow 150ms ease;
	}

	.submission-card:hover,
	.submission-card:focus-visible {
		transform: translateY(-4px);
		border-color: var(--accent, #3f51b5);
		box-shadow: 0 18px 35px rgba(15, 15, 35, 0.35);
	}

	.submission-card:focus-visible {
		outline: 2px solid var(--accent, #3f51b5);
		outline-offset: 2px;
	}

	.submission-card.expanded {
		width: clamp(300px, 900px, 100%);
		cursor: default;
	}

	.card-header {
		width: 100%;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.card-header h3 {
		margin: 0;
		font-size: 1.15rem;
	}

	.monitor-count {
		margin: 0;
		font-size: 0.9rem;
		color: var(--text-muted, #8f8f8f);
	}

	.card-tags {
		width: 100%;
	}

	.card-subtitle {
		margin: 0 0 0.35rem 0;
		font-size: 0.8rem;
		letter-spacing: 0.05em;
		text-transform: uppercase;
		color: var(--text-muted, #8f8f8f);
	}

	.tag-list {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		padding: 0;
		margin: 0;
		list-style: none;
	}

	.tag-pill {
		font-size: 0.75rem;
		padding: 0.2rem 0.6rem;
		border-radius: 999px;
		background: rgba(63, 81, 181, 0.15);
		border: 1px solid rgba(63, 81, 181, 0.4);
		color: #f5f6ff;
		white-space: nowrap;
	}

	.expanded-actions {
		margin-top: 0.5rem;
		width: 100%;
		display: flex;
		justify-content: space-between;
		gap: 0.75rem;
		flex-wrap: wrap;
	}

	.primary-button,
	.ghost-button {
		border-radius: 999px;
		padding: 0.5rem 1.2rem;
		font-size: 0.9rem;
		font-weight: 600;
		border: 1px solid transparent;
		cursor: pointer;
		transition: background 150ms ease, border-color 150ms ease, color 150ms ease;
	}

	.primary-button {
		background: var(--accent, #3f51b5);
		border-color: var(--accent, #3f51b5);
		color: #ffffff;
	}

	.primary-button:hover {
		background: #5f6de0;
		border-color: #5f6de0;
	}

	.ghost-button {
		background: transparent;
		border-color: rgba(255, 255, 255, 0.3);
		color: inherit;
	}

	.ghost-button:hover {
		border-color: var(--accent, #3f51b5);
		color: var(--accent, #3f51b5);
	}

	.no-results {
		color: var(--text-muted, #8f8f8f);
		font-size: 0.9rem;
	}

	@media (max-width: 1100px) {
		.submission-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (max-width: 720px) {
		.submission-grid {
			grid-template-columns: 1fr;
		}

		.expanded-actions {
			flex-direction: column;
			align-items: stretch;
		}

		.expanded-actions button {
			width: 100%;
			text-align: center;
		}
	}
</style>
