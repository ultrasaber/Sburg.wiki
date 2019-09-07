Welcome to the Sburb wiki!

* [Official documentation](https://github.com/WhatPumpkin/Sburb/wiki)

# Setup

1. Clone this repository.
2. Run `npm install`
3. ???
4. Profit!

# Running Sburg locally

First, build Sburg and copy `Sburb.min.js` to your project folder (`altgenbound` is used as an example):
```
$ cd Sburg
$ ./build.sh
$ mv Sburb.min.js ./projects/altgenbound
```

Sburg is a web application, you'll need a web server to properly load all of its assets locally. The easiest way to do this is through Python, though if you have Apache or XAMPP or something laying around you can use that as well.
```
$ cd Sburg/projects/altgenbound
$ python -m SimpleHTTPServer 8000
# Point your browser to http://localhost:8000/ to play
```

# Project layout

The projects in this repo, including HTML, assets, SburbML and other "deployables", should be in a self-contained folder within `./projects`. This differs from the original WP repository which split its levels and resources in the repository root. Each project should be immediately deployable, the only requirement being to drop a copy of `Sburb.min.js` in the project folder root, which can be made at any time by running `./build.sh`.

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