<h2>Installing the Emacs Ado-mode</h2>
<h3>Basic Installation Instructions</h3>
<p>Emacs is getting more user-friendly all the time (especially <a href="http://aquamacs.org">Aquamacs Emacs</a> on the Mac), but it still has some unixy ways of doing things which allow great freedom at the price of obscure installation instructions.</p>
<ol>
	<li>Be sure you have a pretty recent version of Emacs. Versions 25, 24 and 23 work fine. Version 22 is OK. Version 21 no longer works, because <code>ado-mode</code> uses some newer tools in the newer versions.</li>
	<li>Download the current zip file from <a href="https://github.com/louabill/ado-mode">https://github.com/louabill/ado-mode</a>.</li>
	<li>You will end up with a folder named <code>ado-mode</code>.
	<li>Put the <code>ado-mode</code> folder in a place where Emacs will find it.</li>
	    <li>If you are installing this for yourself only, put the <code>ado-mode</code> folder in the place you keep your other emacs customizations.
		<ul>
			<li>Some versions of emacs have a place dedicated for user-installed packages&mdash;if your Emacs has it, you can find it with <code>C-h v user-emacs-directory</code>.</li>
			<li>If you have no such folder, make an <code>emacs</code> folder in a useful place.</li>
			</ul>
			<li>After you have a place to hold customizations, move the <code>ado-mode</code> folder into it, and remember where you put the <code>ado-mode</code> folder. (For the instructions, I'll assume you put things in this non-standard place:<code>/Universal/Custom/emacs/ado-mode</code>.)</li>
	   <li>Add the following two lines to your initialization file:<br />
			<code>(add-to-list 'load-path "/Universal/Custom/emacs/ado-mode/lisp")</code><br />
			<code>(require 'ado-mode)</code><br />
		  (The initialization file used to be called the <code>.emacs</code> file, but what is named on your system depends on the type of Emacs you are running. If you are unfamiliar with such files, open up Emacs and use <code>C-h i</code> to bring up info, then type <code>m em RET m init file</code> (emacese for <em>menu emacs</em>, and then <em>menu init file</em>) to read the docs on initialization files</code>.))</li>
	</ul>
	<li> This ado-mode is very customizable&mdash;it is made to automatically store new ado-files in a special directory designated by you, put your name and affiliation at the end of any help files you write, and the like. It also needs to be able to find its templates for do-files, ado-files and help files. You can set all these from within Emacs by using  <code>M-x customize-group RET ado</code>, and pay close attention to the group called <strong>Ado Essentials</strong>. </li>
	<dl>If you would rather work with customization files directly, there are two files in the ado-mode/setup_aids folder called <code>site_scrap.el</code> and <code>personal_scrap.el</code>. It might be worth peeking at these so that you can see what is set.
	<ul>
	<dt><code>site_scrap.el</code></dt>
	<dd>contains the code needed for ado-mode to run, but nothing for individual usage.</dd>
	<dt><code>personal_scrap.el</code></dt>
	<dd>contains a very few of the variables you might want to set&mdash;you will still want to work inside the built-in customizations</dd>
	</dl>
 	</ul>
	     
</ol>
<h3>Changing appearance</h3>

	<p>You will likely want to change the default colors for the font highlighting. Here is a screenshot of the highlighting I use, and which I find quite readable:</p>
	<div style="text-align: center;"><img src="ado_highlighting.png" width="880" height="646" alt="highlighing example"></div>
	<p>The font-locking can be changed either by customizing the <code>ado-mode</code> faces directly using <code>M-x customize-group ado-font-lock</code>, or by changing the <code>font-lock</code> faces which are inherited by the ado-mode via <code>M-x customize-group font-lock-faces</code>. I prefer the latter, because changes will then stick for all other programming languages (but it requires knowing which ado-mode names come from which Emacs names). In any case, here are the actual colors from the above screen-shot:</p>
	<ul>
		<li>comment: firebrick</li>
		<li>string: magenta</li>
		<li>harmful: red</li>
		<li>harmless: blue</li>
		<li>subcommands: DeepSkyBlue2</li>
		<li>macros: green3</li>
		<li>functions: OrangeRed2</li>
		<li>constants: purple2</li>
		<li>obsolete: background -- grey80, foreground -- red bold</li>
	</ul>
	<p>To see what colors are available in Emacs, try <code>M-x list-colors-display</code>.</p>
	<p>If you want to change the default font, set it from within Emacs by using <code>M-x customize</code>, and then clicking the <code>Faces</code>, <code>Basic Faces</code>, and then click the <code>show</code> button next to <strong>Default</strong> face. This will avoid all the platform specific methods for referring to fonts.</p>
	<h3>Troubleshooting</h3>
	<p>If you run into trouble, because you keep getting <code>Symbol's function definition is void: line-number-at-pos</code> errors, put the following into your <code>.emacs</code> file: <code>(require 'ado-hacks)</code>. This should cause the proper function get loaded without having it interfere with future updates. (This problem should be long gone because it was an Emacs 21.something bug.)</p>
	
<p>If you have any trouble with the installation instructions, <a href="&#109;&#97;&#105;&#108;&#116;&#111;:&#98;&#114;&#105;&#115;&#105;&#110;&#103;&#64;&#109;&#97;&#99;&#46;&#99;&#111;&#109;">drop me a line</a> so that I can fix them.</p>

<p>If you would like keep up with updates, subscribe to <a href="http://twitter.com/statuses/user_timeline/106578815.rss">http://twitter.com/statuses/user_timeline/106578815.rss</a>, which is the @adomode Twitter account. This seems like an easy way to have a very-low-traffic RSS feed without any maintenance.</p>
