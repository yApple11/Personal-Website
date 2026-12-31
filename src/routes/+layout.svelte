<svelte:head>
	    <script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/4.4.0/model-viewer.min.js"></script>
        <link rel="stylesheet" href="/styles.css" />
        <link rel="icon" href="/logo.png">
</svelte:head>

<!--This can be used to put a nav or something on every page-->
<script>
        let { children } = $props();
</script>
<style>
.whole-top{
	position: relative;
	top: 0;
	left: 6vw;
	background: #E8CB86;
	border: 3px solid black;
	border-radius: 3vw;
	width: 80%;
}
	
.top{
	display: flex;
	justify-content: center;
	gap: 1vw;
}

nav {
	display: flex;
	justify-content: center;
	gap: 2vw;
}
a {
	transition: transform 0.1s ease;
	text-decoration: none;
}
a:hover {
	transform: scale(1.1);
}

</style>
<div class="whole-top">
	<div class="top">
		<a class="top" id="github-logo" href="https://www.github.com/yapple11" aria-label="GitHub profile"><model-viewer
		interaction-prompt="none" camera-controls disable-zoom camera-orbit="0deg 90deg auto"
		auto-rotate auto-rotate-delay="2000" rotation-per-second="1000%" 
		src="/GitHubLogo_matte_black.glb" style="height: 4vw; width:4vw;" alt="github logo"></model-viewer>
		</a>
		<h2>What do you want to see?</h2>
	</div>
	<nav>
		<a href="/">Home</a>
		<a href="/projects">Projects</a>
		<a href="/info">More about me</a>
		<a href="/coolness">Cool stuff</a>
		<!--<a href="/stats">coding stats</a>-->
		<!--need to add all of these-->
	</nav>
</div>

{@render children()}
