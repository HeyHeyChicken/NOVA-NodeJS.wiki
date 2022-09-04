<p><b>Prerequisites</b>: If you haven't already, check out our <a href="./5)-Skill-development">Introduction to Skill development</a>.</p>
<h1>Architecture</h1>
<img title="NOVA's architecture"src="https://raw.githubusercontent.com/HeyHeyChicken/NOVA/master/resources/Wiki/Architecture.jpeg"/>
<h1>The blank skill</h1>
<p>We have created an empty skill for you which we have called "Blank Skill" which <a href="https://github.com/HeyHeyChicken/NOVA-Blank-Skill">you can find here</a>.<br/>It is from this skill that we will base our work.</p>
<p>Here is the architecture of the skill that we will explain.</p>
    <ul>
        <li><a href="#resources"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>resources</a></li>
        <ul>
            <li><a href="#screenshots"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>screenshots</a></li>
            <li><a href="#infojson"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>info.json</a></li>
            <li><a href="#github-screenshotjpg"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>github-screenshot.jpg</a></li>
            <li><a href="#nova-iconpng"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-icon.png</a></li>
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
        <li><a href="#packagejson"><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>package.json</a></li>
    </ul>
<p>Not all of these files are necessary.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>resources</h2>
<p>This folder is not essential for the proper functioning of the skill.<br/>It will contain files used by the "Store" tab of the server's GUI.<br/>We still advise you to fill it in before publishing your skill.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>screenshots</h2>
<p>This folder will contain all the images you want users to see when they select your skill in the "Store" tab of the server's GUI.<br/>
It is important that you name them as follows: "1.jpg", "2.jpg", "3.jpg" ...</p>
<p>We recommend that your images are all the same size.<br/>Your images will appear as a carousel (here in red).</p>
<img width="500" src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/screenshots.jpg?raw=true" />
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>info.json</h2>
<p>This file is essential for your skill to be offered to NOVA users.<br/>Here is an example of content:</p>

```json
{
	"worksOffline" : true, // This attribute is used to inform if the skill works offline.
	"description" : { // This attribute is used to describe the skill. It will be displayed in the language set by the user in the "Settings" tab of the server.
		"fr-FR": "Cette compétence est vraiment incroyable, elle vous permettra de ...",
		"en-US": "This skill is really amazing, it will allow you to..."
	},
	"language": [ // This attribute is used to inform users which languages your skill is compatible with.
		"fr-FR",
		"en-US",
		"es-ES",
		"it-IT",
		"de-DE"
	]
}
```
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>github-screenshot.jpg</h2>
<p>Usually, for a GitHub user to understand the usefulness of your skill, you are asked to provide a screenshot of your skill in action.<br/>
This screenshot can be seen in the "README" file (here in red).</p>
<img width="500" src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/GitHubScreenshot.jpg?raw=true" />
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-icon.png</h2>
<p>This image represents the application icon visible in the store.</p>
<img width="500" src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/NOVAIcon.jpg?raw=true" />
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>nova-wallpaper.jpg</h2>
<p>This image will be present in large in the skill store, behind "nova-icon.png", here in red.</p>
<img width="500" src="https://raw.githubusercontent.com/HeyHeyChicken/NOVA/master/resources/Wiki/nova-wallpaper.png" />
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>src</h2>
<p>This folder will contain all the files useful for your skill.<br/>You will find examples below.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>corpus</h2>
<p>This folder contains other folders, one folder per language.<br/>You will be able to define the means of giving instructions to NOVA (triggers), and the way in which it will respond to you.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>fr-FR</h2>
<p>This file contains in this example, the instruction sentences and their answers in French.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>corpus.json</h2>
<p>This file contains in this example, the instruction sentences and their answers in French.<br/>You will notice that the utterance variables are represented by the sign {myVariableName} and that the response variables are represented by the sign %myVariableName%.<br/>If the extraction of variables from utterances does not go well, you can try to specify the maximum number of words they can contain like this: {myVariableName|2} In this case, the variable cannot contain more than two words.<br/>This text comprehension works without learning, which is a good thing, since we don't have enough data, but its operation requires you to fill in all the ways to trigger your actions. It might be redundant, but usually we only have about ten different ways to request an action, and it's fully customizable, you can even put funny things 😁.</p>
<p>If you want to know more about text recognition, <a href="https://github.com/HeyHeyChicken/Non-Natural-Language-Processing">I invite you to look at it repo</a>.</p>

```json
{
  "name": "Random", // The name of your skill.
  "data": [
    {
      "intent": "Random.dice", // The name of the intent
      "utterances": [ // The ways to trigger it
        "Lance un dé",
        "Jette un dé"
      ],
      "answers": [ // The answers
        "Le dé est tomber sur %result%.",
        "%result%"
      ]
    },
    {
      "intent": "Random.between", // The name of the intent
      "utterances": [ // The ways to trigger it
        "Donne-moi un chiffre entre {first|1} et {last|1}",
        "Donne-moi un nombre entre {first|1} et {last|1}",
        "Donne-moi un chiffre aléatoire entre {first|1} et {last|1}",
        "Donne-moi un nombre aléatoire entre {first|1} et {last|1}",
        "Donne-moi un chiffre au hasard entre {first|1} et {last|1}",
        "Donne-moi un nombre au hasard entre {first|1} et {last|1}",
        "Donnez-moi un chiffre entre {first|1} et {last|1}",
        "Donnez-moi un nombre entre {first|1} et {last|1}",
        "Donnez-moi un chiffre aléatoire entre {first|1} et {last|1}",
        "Donnez-moi un nombre aléatoire entre {first|1} et {last|1}",
        "Donnez-moi un chiffre au hasard entre {first|1} et {last|1}",
        "Donnez-moi un nombre au hasard entre {first|1} et {last|1}",
        "Donne-moi un chiffre compris entre {first|1} et {last|1}",
        "Donne-moi un nombre compris entre {first|1} et {last|1}",
        "Donne-moi un chiffre aléatoire compris entre {first|1} et {last|1}",
        "Donne-moi un nombre aléatoire compris entre {first|1} et {last|1}",
        "Donne-moi un chiffre au hasard compris entre {first|1} et {last|1}",
        "Donne-moi un nombre au hasard compris entre {first|1} et {last|1}",
        "Donnez-moi un chiffre compris entre {first|1} et {last|1}",
        "Donnez-moi un nombre compris entre {first|1} et {last|1}",
        "Donnez-moi un chiffre aléatoire compris entre {first|1} et {last|1}",
        "Donnez-moi un nombre aléatoire compris entre {first|1} et {last|1}",
        "Donnez-moi un chiffre au hasard compris entre {first|1} et {last|1}",
        "Donnez-moi un nombre au hasard compris entre {first|1} et {last|1}"
      ],
      "answers": [ // The answers
        "%result%"
      ]
    }
  ]
}
```
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>public</h2>
<p>...</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>CLIENT</h2>
<p>...</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>css</h2>
<p>This folder contains all the CSS files you want to use on the NOVA client GUI.<br/>The file names don't matter.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>img</h2>
<p>This folder contains all the images you want to use on the NOVA client GUI.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/folder.png"/>js</h2>
<p>This folder contains all the javascript files you want to use on the NOVA client GUI.<br/>The file names don't matter.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>client.js</h2>
<p>This file will be executed by the server of a NOVA client.<br/>Among other things, you can add code that will transfer socket calls from the client to the NOVA server and vice versa.</p>
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>index.js</h2>
<p>This file will be executed by the server of NOVA.<br/>In the following example, we define actions linked to previous utterances.</p>

```javascript
const LIBRARIES = {
  Skill: require("../../../Libraries/Skill")
};

class Random extends LIBRARIES.Skill{
  constructor(_main, _settings) {
    super(_main, _settings);
    const SELF = this;

    this.Main.Manager.addAction("Random.dice", function(_intent, _socket){
      _intent.Variables.result = SELF.Random(1, 6);
      _intent.answer(_socket);
    });

    this.Main.Manager.addAction("Random.between", function(_intent, _socket){
      _intent.Variables.result = SELF.Random(_intent.Variables.first, _intent.Variables.last);
      _intent.answer(_socket);
    });
  }

  Random(_first_number, _last_number){
    const SMALLER = _first_number < _last_number ? _first_number : _last_number;
    const BIGGER = _last_number > _first_number ? _last_number : _first_number;
    return Math.floor(Math.random() * (BIGGER - (SMALLER - 1))) + SMALLER;
  }
}

module.exports = Random;
```
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>settings.json</h2>
<p>This file will contain the user-editable settings for your skill.</p>

```json
{
  "Settings": {
    "serverIP": "http://192.168.1.12",
    "serverPort": "32400",
    "token": "abcdefghijklmnopqrstuvwxyz"
  }
}
```
<h2><img height=14 src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Icons/file.png"/>package.json</h2>
<p>This file is initialized by the "npm init" command.<br/>It contains some info like the list of dependencies of your project.</p>

<br/>
<br/>
<br/>
<b>Do you need more information?</b><br/>
<b>Feel free to ask us questions on <a href="//discord.gg/pkWbhDn" rel="nofollow">Discord</a>.</b><br/>
<a href="//discord.gg/pkWbhDn" rel="nofollow"><img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/join-us-discord.png" alt="Discord" width="200"></a><br/>