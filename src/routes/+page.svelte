<script lang="ts">
	import { onMount } from 'svelte';
	// StudentDataItem from '$lib/data' may be useful for typing the API response
	import type { StudentDataItem } from '$lib/data';
	import favicon from '$lib/assets/favicon.svg';
	import '../app.css';

	interface Student {
		id: string;
		name: string;
		age: number;
		averageScore: number;
		activeLabel: 'Yes' | 'No';
		passedLabel: 'Yes' | 'No';
	}

	let loading = $state(true);
	let error = $state('');

	let sortBy = $state<'name' | 'averageScore'>('name');

	// Fetch from GET /api/students, transform the response into the Student type, and assign to students
	let students = $state<Student[]>([]);
	let searchTerm = $state('');
	let showActiveOnly = $state(false);

	// Filter students based on the name and active status
	// Show only active students if the filter is enabled
	// Sort based on names or average scores
	// Derived list is keeping the original student data unchanged while controls update the UI.
	let filteredStudents = $derived(
		students.filter((student) =>
			student.name.toLowerCase().includes(searchTerm.toLowerCase())
		)
		.filter((student) => !showActiveOnly || student.activeLabel === 'Yes')
		.toSorted((a, b) => {
			if (sortBy === 'name') {
				return a.name.localeCompare(b.name);
			}
			return b.averageScore - a.averageScore;
		})
	);



	// Calculates whole-year age and adjusts if the birthday has not happened yet this year.
	function calculateAge(birthdate: string): number {
		const today = new Date();
		const dob = new Date(birthdate);

		let age = today.getFullYear() - dob.getFullYear();

		const hasBirthdayOccurred =
			today.getMonth() > dob.getMonth() ||
			(today.getMonth() === dob.getMonth() && today.getDate() >= dob.getDate());

		if (!hasBirthdayOccurred) {
			age--;
		}

		return age;
	}

	onMount(async () => {
		try {
			loading = true;
			error = '';

			// fetch from /api/students, parse the response as StudentDataItem[], transform into students
			const response = await fetch('/api/students');
			if (!response.ok) {
				throw new Error('Failed to fetch students');
			}
			
			const data: StudentDataItem[] = await response.json();

			students = data.map((student): Student => {
				const averageScore = Math.round(
					(student.scores.math + student.scores.english + student.scores.science) / 3
				);

				return {
					id: String(student.id),
					name: `${student.firstName} ${student.lastName}`,
					age: calculateAge(student.birthdate),
					averageScore,
					activeLabel: student.isActive ? 'Yes' : 'No',
					passedLabel: averageScore >= 60 ? 'Yes' : 'No'
				};
			});

		} catch (err) {
			error = 'Student data could not be loaded.';
			console.error('Student data could not be loaded: ', err);
		} finally {
			loading = false;
		}
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<main class="page">
	<section class="students-container">
		<h1>Students</h1>
		<!-- Show a loading indicator while the API request is in flight. -->
		{#if loading}
			<p class="status">Loading students...</p>
		{:else if error}
			<!-- Handle a failed fetch gracefully with a user-facing message. -->
			<p class="status error">{error}</p>
		{:else}
			<div class="controls">
				<!-- Add a text input to filter cards by student name. -->
				<input
					type="search"
					placeholder="Search students..."
					bind:value={searchTerm}
					class="search-input"
					aria-label="Search students"
				/>
				<!-- Add a control to sort cards by name or average score. -->
				<select bind:value={sortBy}>
					<option value="name">Sort by name</option>
					<option value="averageScore">Sort by average score</option>
				</select>
				<!-- Add a toggle to show only active students. -->
				<label>
					<input
						type="checkbox"
						bind:checked={showActiveOnly}
					/>
					Active students
				</label>
			</div>
			{#if filteredStudents.length === 0}
				<p class="status">No students found.</p>
			{:else}
				<div class="students-grid">
					<!-- The list of students -->
					{#each filteredStudents as student (student.id)}
						<article class="student-card">
							<h2>{student.name}</h2>

							<p class="student-row">
								<span>Age: </span>
								<strong>{student.age}</strong>
							</p>
							<p class="student-row">
								<span>Average score: </span>
								<strong>{student.averageScore}</strong>
							</p>
							<p class="student-row">
								<span>Active: </span>
								<strong class:no-value={student.activeLabel === 'No'}>{student.activeLabel}</strong>
							</p>
							<p class="student-row">
								<span>Passed: </span>
								<strong class:no-value={student.passedLabel === 'No'}>{student.passedLabel}</strong>
							</p>
							<p class="student-row">
								<span>ID: </span>
								<strong>{student.id}</strong>
							</p>
						</article>
					{/each}
				</div>
			{/if}
		{/if}
	</section>
</main>

<style>
	.page {
		background-color: #F7F3ED;
		padding: 64px 20px 50px;
		min-height: 100vh;
		font-family: Verdana, sans-serif;
	}

	.students-container {
		max-width: 1024px;
		margin: 0 auto;
	}

	.students-container h1 {
		font-family: Tahoma, sans-serif;
		color: #4B3D47;
		font-weight: 700;
		font-size: 32px;
		line-height: 1;
		letter-spacing: -0.02em;
		margin-bottom: 20px;
	}

	.status {
		font-size: 18px;
		color: #4B3D47;
	}

	.status.error {
		color: #EC3254;
		font-weight: 700;
	}

	.controls {
		margin-bottom: 16px;
		display: flex;
		flex-direction: row;
		gap: 16px;
		flex-wrap: wrap;
		font-size: 14px;
	}

	.controls input, 
	.controls select {
		padding: 6px 10px;
		border-radius: 4px;
		border: 1px solid #ccc;
		background-color: #FFFFFF;
		color: #4B3D47;
	}

	.controls label {
		color: #4B3D47;
		display: flex;
		align-items: center;
		gap: 8px;
		white-space: nowrap;
	}

	.students-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 30px;
	}

	.student-card {
		background-color: #FFFFFF;
		border-radius: 6px;
		padding: 17px 20px 14px;
		box-shadow: 0px 6px 20px 0px rgba(86, 87, 75, 0.14);
	}

	.student-card h2 {
		font-size: 24px;
		color: #4B3D47;
		font-weight: 700;
		letter-spacing: -0.04em;
		text-align: left;
		margin-bottom: 8px;
	}

	.student-row {
		color: #6F626B;
		font-weight: 400;
		font-size: 20px;
		letter-spacing: -0.04em;
		margin-bottom: 5px;
		display: flex;
		justify-content: space-between;
	}

	.student-row:last-child {
		margin-bottom: 0;
	}

	.student-row strong {
		color: #000000;
		font-weight: 700;
	}
	.student-row strong.no-value {
		color: #EC3254;
	}


	/* Mobile Layout */
	@media (max-width: 768px) {
		.page {
			padding: 32px 16px;
		}

		.students-grid {
			grid-template-columns: 1fr;
		}

		.controls {
			width: 100%;
			padding: 6px 0;
		}

		.controls input[type="search"], 
		.controls select {
			width: 100%;
		}
	}


</style>
