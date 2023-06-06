# Debugging

This guide will help you set up debugging features in VSCode so you can set breakpoints, inspect variables, and other features while running the code. This will help you be more efficient when trying to fix bugs than if you were to only use `console.log`.

## Setup

**NOTE: These directions will need to be followed for each project. That means you will have to repeat this twice, once for the frontend project, and once for the backend project.**

### Setup for Frontend Debugging

1. Open the "Run and Debug" panel in the VSCode sidebar.

![Run and Debug Panel Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/3e76ba93-da3c-40e2-a7f5-cc89f2b96673)

2. Click on the link in "To customize Run and Debug **create a launch.json file**" to create a launch.json file inside of the `.vscode` folder. A popup will ask you to select a debugger, select **Web App (Chrome)**.

You should now see something similar to the following inside of `.vscode/launch.json`:

```jsonc
{
	// Use IntelliSense to learn about possible attributes.
	// Hover to view descriptions of existing attributes.
	// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
	"version": "0.2.0",
	"configurations": [
		{
			"type": "chrome",
			"request": "launch",
			"name": "Launch Chrome against localhost",
			"url": "http://localhost:8080",
			"webRoot": "${workspaceFolder}"
		}
	]
}
```

You will need to change the port number to `5100`.

```jsonc
"url": "http://localhost:5100"
```

That's it, the setup for frontend is done. Now visit [Debugging the Frontend](#debugging-the-frontend) to see how to run the frontend with debugging enabled.

### Setup for Backend Debugging

1. Open the "Run and Debug" panel in the VSCode sidebar.

![Run and Debug Panel Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/3e76ba93-da3c-40e2-a7f5-cc89f2b96673)

2. Click on the link in "To customize Run and Debug **create a launch.json file**" to create a launch.json file inside of the `.vscode` folder. A popup will ask you to select a debugger, select **Node.js**.

You should now see something similar to the following inside of `.vscode/launch.json`:

```jsonc
{
	// Use IntelliSense to learn about possible attributes.
	// Hover to view descriptions of existing attributes.
	// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
	"version": "0.2.0",
	"configurations": [
		{
			"type": "node",
			"request": "launch",
			"name": "Launch Program",
			"skipFiles": [
				"<node_internals>/**"
			],
			"program": "${workspaceFolder}/server.ts",
			"outFiles": [
				"${workspaceFolder}/**/*.js"
			]
		}
	]
}
```

3. You will need to make the following changes:

   * Change `program` to `"${workspaceFolder}/server.ts"`
   * Change `outFiles` to `"${workspaceFolder}/dist/**/*.js*"`
   * Add `"preLaunchTask": "npm: build:dev"`
   * Add `"internalConsoleOptions": "openOnSessionStart"`

Your `launch.json` file should now look similar to this:

```jsonc
{
	// Use IntelliSense to learn about possible attributes.
	// Hover to view descriptions of existing attributes.
	// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
	"version": "0.2.0",
	"configurations": [
		{
			"type": "node",
			"request": "launch",
			"name": "Launch Program",
			"skipFiles": [
				"<node_internals>/**"
			],
			"program": "${workspaceFolder}/server.ts",
			"outFiles": [
				"${workspaceFolder}/dist/**/*.js"
			],
			"preLaunchTask": "npm: build:dev",
			"internalConsoleOptions": "openOnSessionStart"
		}
	]
}
```

4. Now you will need to create `.vscode/tasks.json`. To do this, open up VSCode's Command Palette (default keybind is `Ctrl+Shift+p`) and search for `Tasks: Configure Task`. It will prompt you to "Select a task to configure". Search for `npm: build:dev`.

The generated `tasks.json` file should look like this:

```jsonc
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "npm",
			"script": "build:dev",
			"group": "build",
			"problemMatcher": [],
			"label": "npm: build:dev",
			"detail": "npx tsc --project tsconfig.development.json"
		}
	]
}
```

That's it, the setup for backend is done. Now visit [Debugging the Backend](#debugging-the-backend) to see how to run the backend with debugging enabled.

## Debugging

Now that setup is done, you're ready to debug. This is not an all-inclusive course on how debugging works and is only intended to show you how to setup debugging. You can find videos about how to debug in VSCode on YouTube, such as [How to use the Debugger in VSCode to debug Node.js Applications](https://www.youtube.com/watch?v=qz68RsESlp8).

### Debugging the Frontend

1. Set your breakpoints.

![Breakpoint Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/f9f5b6fe-6bc5-442a-adc7-e747c8876ea3)

2. Run the server with `npm run dev`.
3. Go to the Run and Debug sidebar and click on the green play button (make sure `Launch Chrome against localhost` is selected). Chrome should launch and visit the website at `localhost:5100`.

![Play Button Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/14c22613-27ac-40e7-a762-8e77b9e5bd52)

4. Verify that when your code reaches the breakpoints you set, execution pauses and the lines with the breakpoints are highlighted in VSCode.

![Breakpoint Triggered Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/0442efd7-3e3f-4425-8851-c06709e4c8cc)

### Debugging the Backend

1. Set your breakpoints.
2. Ensure that the server is **NOT** running.
3. Go to the Run and Debug sidebar and click on the green play button (make sure `Launch Program` is selected). The server should launch and with the debugger enabled. You should see a message in the console along the lines of `Executing task: npm run build:dev`.

![Debugger Build Task Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/cd6bc6be-032f-4812-9c77-de0847550e7f)

4. Verify that when your code reaches the breakpoints you set, execution pauses and the lines with the breakpoints are highlighted in VSCode.

![Breakpoint Triggered 2 Image](https://github.com/CommunityFocus/CommunityFocus/assets/6940264/a96199cc-9bbd-4c5f-93be-3945c2330c8a)
