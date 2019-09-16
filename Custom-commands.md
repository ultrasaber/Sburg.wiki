Eventually we're probably going to have a requirement to add custom commands to Sburg. This is a change to the core engine itself-- this document will go over the steps to create a new command and invoke it in a level using an Action.

# Step 1: Code the action
 
Open up `src/commands.js` and add a new function:

```
commands.myCustomCommand = function(info){
	// add some code here
	console.log(info);
}
```

# Step 2: Rebuild Sburg, add it to your project folder

```
$ npm run build
$ cp Sburb.min.js ./projects/myProject/
```

# Step 3: Invoke the command in an Action:

Open up your level XML and invoke the command like any other Action.

```  		
<action command='myCustomCommand' name='My Command'>
  <args>
  	Insert some arguments here.
  </args>
</action>
```

The contents of the `args` tag will be passed into the command function as the `info` variable.
