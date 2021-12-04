<h1>Intro</h1>
<p>Skills are the applications that provide different functionality to users. Creating a skill requires at least some basic technical experience, some installation of NOVA, some idea of what your skill will do and how people will use it.</p>
<h1>Technical Requirements</h1>
<h2>JavaScript programming language</h2>
<p>Skills for NOVA are written using the JavaScript programming language. A simple skill can be a great way for new developers to try JavaScript in a real project, while experienced programmers will quickly see the powerful possibilities available in a well-designed skill.</p>
<p>If you're unfamiliar with the basics of JavaScript, check out one of the many online tutorials to get you started. If you are completely new to programming, you may want to take an introductory programming course.</p>
<h2>Github account</h2>
<p>Skills are hosted on <a href="https://github.com/">Github</a>, so you will need to create an account there if you don't already have one. It is good to have a basic understanding of the <a href="https://git-scm.com/video/get-going">Git basics</a> and <a href="https://guides.github.com/activities/hello-world/">GitHub basics</a>.</p>
<h2>Running NOVA</h2>
<p>To test your skills, you will need to set up a NOVA device. Currently, NOVA can be installed  on a Windows, a Mac, an Ubuntu, a Raspberry...</p>
<h1>What makes a good Skill?</h1>
<h2>Fulfilling a need the user has</h2>
<p>Good Skills meet one or more of the user's needs. Popular Skills are popular because people use them frequently - for instance, to set alarms, reminders, or to identify the time in other time zones. On the other hand, a Skill that, say, recites π to 100 digits might be pretty cool, but when was the last time you needed to know π to 100 digits? Contrast that with the last time you set a reminder on your phone.</p>
<h3>Having an easy to use voice interface</h3>
<p>Just like a web page with a thoughtfully-designed interface is much more pleasant to use, a Skill with a well-designed voice interface is a delight, not a chore, to use. You should anticipate the task the user is trying to accomplish, and how to make that as straightforward as possible.</p>
<p>If you have an idea for a Skill, it's a great idea to join our <a href="https://discord.gg/pkWbhDn">Discord</a> and share what your plans are. You'll be able to get constructive and helpful feedback on your Skill from an experienced community.</p>
<h1>Skill terminology</h1>
<p>Make sure to check our Glossary to understand all the terms used in relation with skills.</p>








<h1>The blank skill</h1>
<p>We have created an empty skill for you which we have called "Blank Skill" which <a href="https://github.com/HeyHeyChicken/NOVA-Blank-Skill">you can find here</a>.<br/>It is from this skill that we will base our work.</p>
<p>Here is the architecture of the skill that we will explain.</p>
<ul>
    <li><a href="#nova-blank-skill"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>NOVA-Blank-Skill</a></li>
    <ul>
        <li><a href="#resources"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>resources</a></li>
        <ul>
            <li><a href="#screenshots"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>screenshots</a></li>
            <li><a href="#github-screenshotjpg"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>github-screenshot.jpg</a></li>
            <li><a href="#nova-iconpng"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-icon.png</a></li>
            <li><a href="#nova-infojson"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-info.json</a></li>
            <li><a href="#nova-wallpaperjpg"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-wallpaper.jpg</a></li>
        </ul>
        <li><a href="#src"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>src</a></li>
        <ul>
            <li><a href="#corpus"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>corpus</a></li>
            <ul>
                <li><a href="#fr-fr"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>fr-FR</a></li>
                <ul>
                    <li><a href="#corpusjson"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>corpus.json</a></li>
                </ul>
            </ul>
            <li><a href="#public"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>public</a></li>
            <ul>
                <li><a href="#client"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>CLIENT</a></li>
                <ul>
                    <li><a href="#css"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>css</a></li>
<li><a href="#img"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>img</a></li>
                    <li><a href="#js"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>js</a></li>
                    <li><a href="#clientjs"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>client.js</a></li>
                </ul>
            </ul>
            <li><a href="#indexjs"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>index.js</a></li>
            <li><a href="#settingsjson"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>settings.json</a></li>
        </ul>
        <li><a href="#gitignore"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>.gitignore</a></li>
        <li><a href="#license"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>LICENSE</a></li>
        <li><a href="#packagejson"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>package.json</a></li>
        <li><a href="#readmemd"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>README.md</a></li>
    </ul>
</ul>
<p>Not all of these files are necessary.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>NOVA-Blank-Skill</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>resources</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>screenshots</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>github-screenshot.jpg</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-icon.png</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-info.json</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-wallpaper.jpg</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>src</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>corpus</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>fr-FR</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>corpus.json</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>public</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>CLIENT</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>css</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>img</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>js</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>client.js</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>index.js</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>settings.json</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>.gitignore</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>LICENSE</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>package.json</h2>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>README.md</h2>