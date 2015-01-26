{% block content %}
	<h2>Getting started</h2>
	<p>
		It is really easy to get started. Just install <a href="http://golang.org/">Golang</a> and you should be ready to rock in just a few seconds!
	</p>

	<h3>Building</h3>
	<h4>Unix</h4>
	<pre>$ git clone git@github.com:zegl/Gus.git
$ cd Gus
$ go build -o Gus ./src</pre>

	<h4>Windows</h4>
	<pre>C:\Go\bin\go.exe build -o .\Gus.exe .\src</pre>

	<h3>Executing</h3>
	<p>
		When you have your Gus binary ready you're ready to rock, just execute <code>Gus /path/to/script.gus</code> and you're done!<br>
		Congratulations on executing your first Gus script!
	</p>

	<h3>Hello World</h3>
	<p>
		One of the main goals of Gus is to have an <i>extremely</i> low point of entery, a Hello World is as simple as
		<pre>IO.Println("Hello World!")</pre>
		<br>
		You're a Gus programmer now! If you have any questions, have found any bugs or want to contribute to the project and of the following methods are great!
		<br><br>
		<ul>
			<li><a href="https://github.com/zegl/Gus/issues">File a ticket</a> in our <a href="https://github.com/zegl/Gus">repository at GitHub</a></li>
			<li>Write to me at Twitter, <a href="https://twitter.com/zegl">@zegl</a></li>
			<li>Sending an email, hi@gustav.tv</li>
		</ul>
	</p>

{% endblock %}