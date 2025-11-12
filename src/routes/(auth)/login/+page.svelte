<script lang="ts">
	let username = $state('');
	let password = $state('');

	function handleSubmit(event: SubmitEvent) {
		event.preventDefault();
		// TODO: Implement login logic
		console.log('Login:', { username, password });
	}
</script>

<main>
	<h2>Login</h2>
	<form onsubmit={handleSubmit}>
		<label for="username">Username:</label>
		<input type="text" id="username" bind:value={username} required />

		<label for="password">Password:</label>
		<input type="password" id="password" bind:value={password} required />

		<button type="submit">Login</button>
	</form>

	<p>Don't have an account? <a href="/auth/register">Register</a></p>
</main>

<style>
	main {
		max-width: 400px;
		margin: 2rem auto;
		padding: 2rem;
	}

	form {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	label {
		font-weight: bold;
	}

	input {
		padding: 0.5rem;
		border: 1px solid #ccc;
		border-radius: 4px;
	}

	button {
		padding: 0.75rem;
		background-color: #4caf50;
		color: white;
		border: none;
		border-radius: 4px;
		cursor: pointer;
	}

	button:hover {
		background-color: #45a049;
	}
</style>
