<p><b>Prerequisites</b>: If you haven't already, check out our <a href="../5)-Skill-development">Introduction to Skill Development</a>. This walk through assumes you:</p>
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