<script lang="ts">
	let firstName: string = $state("firstName")
	let lastName: string = $state("lastName")
	let fullName = $derived.by(() => {
		return `${firstName} ${lastName}`;
	});
	let username = $state("TheArt")
	//  let src: string = 'https://picsum.photos/250/300';
	 let bio = 'Hello, <b>this</b> is me.';

	 $effect(() => {
		if (username || fullName) {
			console.log('User has a username or a full name.');
		}
	});

</script>

<!-- <img {src} alt="A photo of {fullName}" /> -->
<!-- <input
	value={userName}
	placeholder="Enter your username"
	oninput={(e) => {
		userName = e.currentTarget.value;
	}}
/> -->
<input bind:value={firstName}/>
<input bind:value={lastName}/>
<input bind:value={username} placeholder="Enter your username" />

<h1>{username || fullName}</h1>
<p>{@html bio}</p>


<style>
	h1 {
		color: red;
	}
</style>

