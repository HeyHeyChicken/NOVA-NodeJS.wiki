<div align=center>
<img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/github-logo.svg" alt="NOVA" width="300">
<br/><br/>
Welcome to the NOVA wiki!
</div>
<h1>Introduction</h1>
<h2>What is NOVA?</h2>
<p>NOVA is an open source virtual assistant created in <a href="https://nodejs.org/">Node.js</a> that can run entirely offline.<br/>
Unlike other assistant, this one is useless. It only has the capacity to learn skills that you will install for him. With this architecture, your assistant can only do what you want, and only communicates with services you have chosen.</p>
<h2>What do I need?</h2>
<p>To start, you just need computer (it can be a Windows, a Mac, an Ubuntu, a Raspberry...), but we recommend that you have speakers and a microphone.</p>
<h2>Getting Started</h2>
<p>There is only one mandatory thing to install: <a href="https://nodejs.org/">Node.js</a>.<br/></p>
<h3>Installation</h3>
<p>1) The easiest way to try out NOVA is using <a href="https://git-scm.com/">Git</a>.<br/>After installing Git, open your terminal and run the following command:</p>

`git clone https://github.com/HeyHeyChicken/NOVA.git`<br/>
<p>2) Install packages</p>

`cd NOVA`<br/>
`npm install`<br/>
<h3>Usage</h3>
<p>1) Launch this command.</p>

`node index.js`<br/>
<p>2) If you start the launcher for the first time, it will ask you if you want to launch a client or/and a server.<br/>
If you need to change it in the future, you'll have to edit the "/settings.json".</p>
<p>3) Now you will have to go to the server (the default address is: <a href="http://localhost:8080/"> http://localhost:8080/</a>) and accept the license agreement.</p>
<img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/FirstBootAcceptLicenseAgreement.jpg" />
<p>4) You can choose your favorite language.</p>
<img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/FirstBootChooseLanguage.jpg" />
<h3>Install skills</h3>
<p>If you want to make your assistant useful, you will need to install skills.<br/>
The first skill that we advise you to install is called "ChatBot".</p>
<p>1) Head to the "Skills" page.</p>
<img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/Skills.jpg" />
<p>2) Click on the "ChatBot" skill, then click on the "Install" button.</p>
<img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/InstallSkill.jpg" />
<p>The server and clients should restart, and a green logo will confirm the installation of your skill.</p>
<img src="https://github.com/HeyHeyChicken/NOVA/blob/master/resources/Wiki/ChatBotSkill.png" />