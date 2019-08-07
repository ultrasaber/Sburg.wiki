Welcome to the Sburb wiki!

* [Official documentation](https://github.com/WhatPumpkin/Sburb/wiki)

# Running Sburb locally

Sburb is a web application, you'll need a web server to properly load all of its assets locally. The easiest way to do this is through Python, though if you have Apache or XAMPP or something laying around you can use that as well.
```
$ cd Sburb
$ python -m SimpleHTTPServer 8000
# Point your browser to http://localhost:8000/ to play
```

# Dialogue trees

This is an example dialogue tree in a room file, using the `presentAction` command to create a menu of dialogue choices.

```
<character class='karkat' name='dialogueTest' x='300' y='500'>
	<action command='talk' name='Dialogue test.'>
		<args>
			@karkat_talk This is a dialogue test.
		</args>
		<action command='presentAction'>
			<args>
				<action command='talk' name='Yes.'>
					<args>
						@meenah_talk Yes.
					</args>
				</action>
				<action command='talk' name='No.'>
					<args>
						@meenah_talk No.
					</args>
				</action>
			</args>
		</action>
	</action>
</character>
```