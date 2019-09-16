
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