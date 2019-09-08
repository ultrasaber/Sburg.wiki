Welcome to the Sburb wiki! This is mostly a place to store documentation about certain things that don't belong in comments or the README. This is by no means a "how to Sburb" resource, for that you may want to refer to the original source code and documentation below:

* [Official documentation](https://github.com/WhatPumpkin/Sburb/wiki)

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