    <svelte:head>
        <script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/4.4.0/model-viewer.min.js"></script>
        <link rel="stylesheet" href="/styles.css" />
        <link rel="icon" href="/logo.png">

        <title>My Personal Website</title>
    </svelte:head>
    <div class="header">
        <div class="header" id="github">
            <a href="https://www.github.com/yapple11"><model-viewer 
                interaction-prompt="none" camera-controls disable-zoom camera-orbit="0deg 90deg auto"
                auto-rotate auto-rotate-delay="2000" rotation-per-second="1000%" 
                alt=github logo src="/GitHubLogo_matte_black.glb" style="height: 4vw; width:4vw;"></model-viewer>
            </a>
        </div>
        <div class="header" id="title">
            <h1>Welcome to my personal website</h1>
        </div>
    </div>
        <div class="info">
            <div class="info" id="logo">
                <!--Add change color and material from https://modelviewer.dev/examples/scenegraph/#changeColor-->
                <model-viewer camera-orbit="0deg 90deg auto" camera-controls autoplay animation-name="Switch_Sides" interaction-prompt="none" disable-zoom alt="yadodecahedron" src="/yadoddecahedron.glb" style="height: 30vw; width:30vw;"></model-viewer>
            </div>
            <div class="info" id="info">
                <h2>My name is Yaseen Baladi and I'm a Sophmore at <a href = "https://walnuthillseagles.com/home/">Walnut Hills High School</a>. I'm the founder and leader of the <a href="https://nutsandbolts.vercel.app">Nuts and Bolts club</a> and am in charge of the webiste for <a href="https://sites.google.com/cincinnatips.org/walmun/home">Walnut Hills's Model UN</a>. I also play <a href="/waterpolo">waterpolo</a>.</h2>
            </div>

        </div>

        <h2>So what do you want to know about me</h2>
        <div class="buttons">
            <div class="buttons" id="projects"><button><a href="/projects">projects</a></button></div>
            <div class="buttons" id="info"><button><a href="/info">further information about me</a></button></div>
            <div class="buttons" id="info"><button><a href="/coolness">some random cool stuff</a></button></div>
        </div>
