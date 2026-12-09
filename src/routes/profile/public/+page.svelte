<script lang="ts">
	import { supabase } from '$lib/supabaseClient';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import ReviewsSection from '$lib/components/ReviewsSection.svelte';
	import VerifiedReportNotice from '$lib/components/VerifiedReportNotice.svelte';
	import {
		resolveMemberStatus,
		canUseVerifiedFeatures,
		type MemberStatus,
		VERIFIED_ONLY_MESSAGE
	} from '$lib/membershipAccess';

	type PublicProfile = {
		first_name: string;
		last_name: string;
		is_verified: boolean;
		car_make: string;
		car_year: string;
		car_model: string;
		color: string;
		gender: string;
		bio: string;
		languages: string[];
		ride_preferences: string[];
		profile_photo_url: string;
	};

	let loading = true;
	let viewingOwnProfile = true;
	let viewedProfileId = '';
	let reportDescription = '';
	let reportingUser = false;
	let reportMessage = '';
	let reportError = '';
	let profileLoadError = '';
	let viewerMemberStatus: MemberStatus = 'free';
	let profile: PublicProfile = {
		first_name: '',
		last_name: '',
		is_verified: false,
		car_make: '',
		car_year: '',
		car_model: '',
		color: '',
		gender: '',
		bio: '',
		languages: [],
		ride_preferences: [],
		profile_photo_url: ''
	};

	const ridePreferenceOptions = [
		'No smoking',
		'No pets',
		'Music',
		'Talkative',
		'Air conditioning',
		'Food allowed'
	];

	const languageOptions = [
		'English', 'French', 'Spanish', 'German', 'Italian', 'Portuguese', 'Arabic', 'Chinese', 'Japanese', 'Korean'
	];
	const publicProfileColumns =
		'id, public_id, first_name, last_name, is_verified, status, car_make, car_year, color, gender, bio, languages, ride_preferences, profile_photo_url';

	function mapPublicProfileFromRow(data: Record<string, unknown>): PublicProfile {
		const legacyStatus = String(data.status ?? '').toLowerCase();
		const hasProfilePhoto = Boolean(String(data.profile_photo_url ?? '').trim());
		const isVerified = (Boolean(data.is_verified) || legacyStatus === 'verified') && hasProfilePhoto;

		return {
			first_name: String(data.first_name ?? ''),
			last_name: String(data.last_name ?? ''),
			is_verified: isVerified,
			car_make: String(data.car_make ?? ''),
			car_year: data.car_year ? String(data.car_year) : '',
			car_model: String(data.car_model ?? ''),
			color: String(data.color ?? ''),
			gender: String(data.gender ?? ''),
			bio: String(data.bio ?? ''),
			languages: normalizeOptionSelections(data.languages as string[] | string | null | undefined, languageOptions),
			ride_preferences: normalizeOptionSelections(
				data.ride_preferences as string[] | string | null | undefined,
				ridePreferenceOptions
			),
			profile_photo_url: String(data.profile_photo_url ?? '')
		};
	}

	function cleanArrayItem(value: string): string {
		return value
			.trim()
			.replace(/^\{+|\}+$/g, '')
			.replace(/^\[+|\]+$/g, '')
			.replace(/^"+|"+$/g, '')
			.replace(/\\,/g, ',')
			.replace(/\\\\/g, '\\')
			.replace(/\\"/g, '"')
			.trim();
	}

	function splitEscapedCommaString(value: string): string[] {
		return value.split(/(?<!\\),/).map(cleanArrayItem).filter(Boolean);
	}

	function parsePostgresArrayLiteral(value: string): string[] {
		const content = value.slice(1, -1);
		const items: string[] = [];
		let current = '';
		let inQuotes = false;
		let escaped = false;

		for (const character of content) {
			if (escaped) {
				current += character;
				escaped = false;
				continue;
			}

			if (character === '\\') {
				escaped = true;
				current += character;
				continue;
			}

			if (character === '"') {
				inQuotes = !inQuotes;
				current += character;
				continue;
			}

			if (character === ',' && !inQuotes) {
				const cleaned = cleanArrayItem(current);
				if (cleaned) items.push(cleaned);
				current = '';
				continue;
			}

			current += character;
		}

		const cleaned = cleanArrayItem(current);
		if (cleaned) items.push(cleaned);

		return items;
	}

	function normalizeOptionSelections(
		value: string[] | string | null | undefined,
		allowedOptions: string[]
	): string[] {
		const normalizedSource = normalizeArrayField(value).join(' | ').toLowerCase();

		return allowedOptions.filter((option) => normalizedSource.includes(option.toLowerCase()));
	}

	function normalizeArrayField(value: string[] | string | null | undefined): string[] {
		if (Array.isArray(value)) {
			return value
				.flatMap((item) => normalizeArrayField(item))
				.map(cleanArrayItem)
				.filter(Boolean);
		}

		if (typeof value === 'string') {
			const trimmedValue = value.trim();

			if (!trimmedValue) {
				return [];
			}

			if (trimmedValue.startsWith('[') && trimmedValue.endsWith(']')) {
				try {
					const parsed = JSON.parse(trimmedValue);
					return normalizeArrayField(parsed as string[]);
				} catch {
					// Fall back to comma-splitting below when stored data is not valid JSON.
				}
			}

			if (trimmedValue.startsWith('{') && trimmedValue.endsWith('}')) {
				return parsePostgresArrayLiteral(trimmedValue);
			}

			return splitEscapedCommaString(trimmedValue);
		}

		return [];
	}

	function hasSavedSearchUrl() {
		if (typeof sessionStorage === 'undefined') {
			return false;
		}

		const saved = sessionStorage.getItem('lastSearchUrl');
		return !!saved && saved.startsWith(resolve('/search'));
	}

	function goBackFromPublicProfile() {
		if (hasSavedSearchUrl() && !viewingOwnProfile) {
			goto(resolve('/search'));
			return;
		}

		goto(resolve(viewingOwnProfile ? '/profile' : '/dashboard'));
	}

	async function getSessionAccessToken(): Promise<string | null> {
		const {
			data: { session }
		} = await supabase.auth.getSession();

		return session?.access_token ?? null;
	}

	function parsePositiveInt(value: string | null): number | null {
		if (!value || !/^\d+$/.test(value)) {
			return null;
		}

		const parsed = Number.parseInt(value, 10);
		if (!Number.isFinite(parsed) || parsed <= 0) {
			return null;
		}

		return parsed;
	}

	async function submitUserReport() {
		if (viewingOwnProfile || !viewedProfileId || !canUseVerifiedFeatures(viewerMemberStatus)) return;

		reportMessage = '';
		reportError = '';

		const description = reportDescription.trim();
		if (!description) {
			reportError = 'Please describe the issue.';
			return;
		}

		const token = await getSessionAccessToken();
		if (!token) {
			reportError = 'Session expired. Please sign in again.';
			goto(resolve('/auth/login'));
			return;
		}

		reportingUser = true;
		try {
			const response = await fetch('/api/reports', {
				method: 'POST',
				headers: {
					'Content-Type': 'application/json',
					Authorization: `Bearer ${token}`
				},
				body: JSON.stringify({
					targetType: 'user',
					targetUserId: viewedProfileId,
					description
				})
			});

			const payload = await response.json();
			if (!response.ok) {
				if (response.status === 403) {
					viewerMemberStatus = 'free';
					reportError = '';
					reportMessage = '';
					return;
				}

				reportError = payload?.error || 'Unable to send report right now.';
				return;
			}

			const reportId = payload?.reportId;
			reportMessage = reportId
				? `Report sent (ID: ${reportId}). Our admin team will review it.`
				: 'Report sent. Our admin team will review it.';
			reportDescription = '';
		} catch {
			reportError = 'Unexpected error while sending report.';
		} finally {
			reportingUser = false;
		}
	}

	onMount(async () => {
		profileLoadError = '';
		const { data: authData } = await supabase.auth.getUser();
		if (!authData.user) {
			goto(resolve('/auth/login'));
			return;
		}

		const { data: viewerProfile } = await supabase
			.from('profiles')
			.select('status, is_verified, membership_paid, membership_expires_at')
			.eq('id', authData.user.id)
			.maybeSingle();

		viewerMemberStatus = resolveMemberStatus({
			status: viewerProfile?.status,
			isVerified: viewerProfile?.is_verified,
			membershipPaid: viewerProfile?.membership_paid,
			membershipExpiresAt: viewerProfile?.membership_expires_at
		});

		const requestedPublicProfileId = parsePositiveInt($page.url.searchParams.get('pid'));
		const requestedProfileId = $page.url.searchParams.get('id');
		const profileId = requestedProfileId || authData.user.id;

		if (requestedPublicProfileId) {
			if (!canUseVerifiedFeatures(viewerMemberStatus)) {
				profileLoadError = VERIFIED_ONLY_MESSAGE;
				loading = false;
				return;
			}

			const { data: profileByPublicId, error: profileByPublicIdError } = await supabase
				.from('profiles')
				.select(publicProfileColumns)
				.eq('public_id', requestedPublicProfileId)
				.maybeSingle();

			if (profileByPublicIdError) {
				console.error('Error loading public profile by public id:', profileByPublicIdError);
				profileLoadError = profileByPublicIdError.message || 'Unable to load public profile.';
				loading = false;
				return;
			}

			if (!profileByPublicId) {
				profileLoadError = 'Public profile not found.';
				loading = false;
				return;
			}

			viewedProfileId = String(profileByPublicId.id ?? '');
			viewingOwnProfile = viewedProfileId === authData.user.id;
			profile = mapPublicProfileFromRow(profileByPublicId as Record<string, unknown>);
			loading = false;
			return;
		}

		viewedProfileId = profileId;
		viewingOwnProfile = profileId === authData.user.id;

		let { data, error } = await supabase
			.from('profiles')
			.select(publicProfileColumns)
			.eq('id', profileId)
			.maybeSingle();

		if (!data && viewingOwnProfile && authData.user) {
			const fallbackFirstName =
				authData.user.user_metadata?.full_name?.toString()?.split(' ')[0] ||
				authData.user.user_metadata?.name?.toString()?.split(' ')[0] ||
				authData.user.email?.split('@')[0] ||
				'User';

			await supabase.from('profiles').upsert({
				id: authData.user.id,
				first_name: fallbackFirstName
			});

			const retry = await supabase
				.from('profiles')
				.select(publicProfileColumns)
				.eq('id', profileId)
				.maybeSingle();
			data = retry.data;
			error = retry.error;
		}

		if (error) {
			console.error('Error loading public profile:', error);
			profileLoadError = error.message || 'Unable to load public profile.';
		} else if (data) {
			profile = mapPublicProfileFromRow(data as Record<string, unknown>);
		}

		loading = false;
	});
</script>

{#if loading}
	<div class="min-h-screen public-profile-bg py-10 px-4 sm:px-6 lg:px-8">
		<div class="max-w-4xl mx-auto">
			<div class="profile-card p-7 animate-pulse">
				<div class="h-8 w-56 bg-slate-200 rounded mb-6"></div>
				<div class="flex items-center gap-4 mb-6">
					<div class="h-20 w-20 rounded-full bg-slate-200"></div>
					<div class="space-y-2">
						<div class="h-4 w-40 bg-slate-200 rounded"></div>
						<div class="h-3 w-28 bg-slate-200 rounded"></div>
					</div>
				</div>
				<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
					<div class="h-20 bg-slate-100 rounded-xl"></div>
					<div class="h-20 bg-slate-100 rounded-xl"></div>
					<div class="h-20 bg-slate-100 rounded-xl md:col-span-2"></div>
				</div>
			</div>
			<p class="mt-4 text-center text-sm text-slate-600">Loading public profile...</p>
		</div>
	</div>
{:else}
	<div class="min-h-screen public-profile-bg py-10 px-4 sm:px-6 lg:px-8">
		<div class="pointer-events-none absolute inset-x-0 top-0 h-64 bg-[radial-gradient(circle_at_top_right,rgba(16,185,129,0.18),transparent_58%)]"></div>
		<div class="max-w-4xl mx-auto relative z-10">
			{#if profileLoadError}
				<div class="mb-6 rounded-lg border border-red-200 bg-red-50 px-4 py-3 text-sm text-red-700">
					{profileLoadError}
				</div>
			{/if}
			<div class="rounded-2xl bg-linear-to-r from-emerald-600 via-emerald-500 to-teal-500 p-7 shadow-xl mb-6 text-white border border-emerald-300/30">
				<div class="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
					<div>
						<h1 class="text-3xl font-bold tracking-tight">Public Profile</h1>
						<p class="text-emerald-50/95 mt-1">
							{viewingOwnProfile
								? 'This is how your public profile appears to other users'
								: 'Visible information for drivers and passengers'}
						</p>
					</div>
					<button
						on:click={goBackFromPublicProfile}
						class="w-full md:w-auto px-4 py-2 rounded-lg text-sm font-semibold text-emerald-700 bg-white hover:bg-emerald-50 transition-colors"
					>
						{#if !viewingOwnProfile && hasSavedSearchUrl()}
							← Back to search results
						{:else}
							{viewingOwnProfile ? 'Back to edit' : 'Back to dashboard'}
						{/if}
					</button>
				</div>
			</div>

			<div class="profile-card p-7">
				<div class="flex flex-col sm:flex-row sm:items-center gap-4 mb-6 rounded-2xl border border-slate-200/80 bg-slate-50/80 p-4">
					<div class="relative w-24 h-24 overflow-visible">
						<div class="w-24 h-24 rounded-full bg-slate-200 flex items-center justify-center overflow-hidden ring-4 ring-white shadow-md">
							{#if profile.profile_photo_url}
								<img src={profile.profile_photo_url} alt="Profile" class="w-full h-full object-cover" />
							{:else}
								<svg class="w-8 h-8 text-gray-400" fill="currentColor" viewBox="0 0 24 24">
									<path d="M24 20.993V24H0v-2.996A14.977 14.977 0 0112.004 15c4.904 0 9.26 2.354 11.996 5.993zM16.002 8.999a4 4 0 11-8 0 4 4 0 018 0z"/>
								</svg>
							{/if}
						</div>
						{#if profile.is_verified}
							<span
								class="absolute -right-1 -bottom-1 inline-flex h-8 w-8 items-center justify-center rounded-full border-2 border-white bg-emerald-600 text-white shadow-lg"
								title="Verified member"
								aria-label="Verified member"
							>
								<svg class="h-4.5 w-4.5" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
									<path fill-rule="evenodd" d="M16.704 5.29a1 1 0 010 1.42l-7.02 7.02a1 1 0 01-1.415 0L4.29 9.752a1 1 0 111.415-1.415l3.271 3.272 6.313-6.313a1 1 0 011.415-.006z" clip-rule="evenodd" />
								</svg>
							</span>
						{/if}
					</div>
					<div>
						<h2 class="text-2xl font-semibold text-slate-900">{(profile.first_name || profile.last_name) ? `${profile.first_name} ${profile.last_name}`.trim() : 'No name set'}</h2>
						<p class="text-slate-600 capitalize">{profile.gender || 'Gender not set'}</p>
						{#if profile.is_verified}
							<p class="text-xs font-semibold text-emerald-700 mt-1">Verified member</p>
						{/if}
					</div>
				</div>

				<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
					<div>
						<h3 class="font-medium text-slate-900 mb-2">Bio</h3>
						<p class="text-slate-600">{profile.bio || 'No bio added yet'}</p>
					</div>
					<div>
						<h3 class="font-medium text-slate-900 mb-2">Languages</h3>
						{#if profile.languages.length > 0}
							<div class="flex flex-wrap gap-2">
								{#each profile.languages as lang (lang)}
									<span class="chip chip-emerald">{lang}</span>
								{/each}
							</div>
						{:else}
							<p class="text-slate-600">No languages specified</p>
						{/if}
					</div>
					<div class="md:col-span-2">
						<h3 class="font-medium text-slate-900 mb-2">Ride Preferences</h3>
						{#if profile.ride_preferences.length > 0}
							<div class="flex flex-wrap gap-2">
								{#each profile.ride_preferences as pref (pref)}
									<span class="chip chip-sky">{pref}</span>
								{/each}
							</div>
						{:else}
							<p class="text-slate-600">No preferences specified</p>
						{/if}
					</div>
				</div>

				<div class="border-t border-slate-200 pt-6 mt-6">
					<h3 class="text-lg font-semibold text-slate-900 mb-4">Car Information</h3>
					<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
						<div>
							<h4 class="font-medium text-slate-900 mb-2">Make</h4>
							<p class="text-slate-600">{profile.car_make || 'Not provided'}</p>
						</div>
						<div>
							<h4 class="font-medium text-slate-900 mb-2">Year</h4>
							<p class="text-slate-600">{profile.car_year || 'Not provided'}</p>
						</div>
						<div>
							<h4 class="font-medium text-slate-900 mb-2">Model</h4>
							<p class="text-slate-600">{profile.car_model || 'Not provided'}</p>
						</div>
						<div>
							<h4 class="font-medium text-slate-900 mb-2">Color</h4>
							<p class="text-slate-600">{profile.color || 'Not provided'}</p>
						</div>
					</div>
				</div>

				{#if !viewingOwnProfile}
					<div class="border-t border-slate-200 pt-6 mt-6">
						{#if canUseVerifiedFeatures(viewerMemberStatus)}
							<details class="rounded-lg border border-slate-200 bg-slate-50 p-4">
								<summary class="cursor-pointer text-sm font-medium text-slate-600 hover:text-slate-900">
									Want to report this user?
								</summary>
								<p class="mt-3 text-xs text-slate-500">Your report is confidential and only visible to admins.</p>
								<textarea
									bind:value={reportDescription}
									rows="3"
									maxlength="2000"
									placeholder="Describe the issue with this user... (e.g., inappropriate behavior, spam, etc.)"
									class="mt-3 w-full rounded-md border border-slate-300 bg-white px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-slate-500"
								></textarea>
								{#if reportError}
									<p class="mt-2 text-xs text-red-700">{reportError}</p>
								{/if}
								{#if reportMessage}
									<p class="mt-2 text-xs text-green-700">{reportMessage}</p>
								{/if}
								<button
									type="button"
									disabled={reportingUser}
									on:click={submitUserReport}
									class="mt-3 inline-flex items-center rounded-md border border-slate-300 bg-white px-3 py-2 text-sm font-medium text-slate-700 hover:bg-slate-100 disabled:opacity-60"
								>
									{reportingUser ? 'Sending...' : 'Send report'}
								</button>
							</details>
						{:else}
							<div class="rounded-lg border border-slate-200 bg-slate-50 p-4">
								<VerifiedReportNotice />
							</div>
						{/if}
					</div>
				{/if}

			</div>

			{#if canUseVerifiedFeatures(viewerMemberStatus)}
				<div class="profile-card p-7 mt-6">
					<ReviewsSection userId={viewedProfileId} userName={`${profile.first_name} ${profile.last_name}`.trim()} />
				</div>
			{:else}
				<div class="profile-card p-7 mt-6">
					<p class="text-sm font-semibold text-amber-800">{VERIFIED_ONLY_MESSAGE}</p>
					<a
						href="/pricing"
						class="mt-3 inline-flex items-center rounded-md bg-amber-600 px-4 py-2 text-sm font-medium text-white hover:bg-amber-700"
					>
						Upgrade now
					</a>
				</div>
			{/if}
		</div>
	</div>
{/if}

<style>
	.public-profile-bg {
		background:
			radial-gradient(circle at 12% 10%, rgba(16, 185, 129, 0.08), transparent 28%),
			radial-gradient(circle at 92% 18%, rgba(14, 165, 233, 0.08), transparent 32%),
			linear-gradient(180deg, #f8fafc 0%, #f1f5f9 100%);
	}

	.profile-card {
		background: rgba(255, 255, 255, 0.94);
		border: 1px solid rgba(148, 163, 184, 0.24);
		border-radius: 1rem;
		box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
		backdrop-filter: blur(2px);
	}

	.chip {
		display: inline-flex;
		align-items: center;
		padding: 0.2rem 0.6rem;
		border-radius: 9999px;
		font-size: 0.75rem;
		font-weight: 600;
	}

	.chip-emerald {
		background: #d1fae5;
		color: #065f46;
	}

	.chip-sky {
		background: #e0f2fe;
		color: #075985;
	}
</style>