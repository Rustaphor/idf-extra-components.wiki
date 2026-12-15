В данном документе представлены основные настройки, которые удобны, полезны и могут пригодиться при разработке компонентов. 


## Настройка задач `.vscode/tasks.json`



```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "shell",
			"label": "Docker Build",
			"group": {
				"kind": "build",
				"isDefault": true
			},
			"detail": "Build test-app in Docker container",
			"command": "docker", 
			"args":[
				"run",
				"--rm",
				"-v",
				{
					"value": "${cwd}:/test-comp",
					"quoting": "strong"
				},
				"-w",
				{
					"value": "/test-comp",
					"quoting": "strong"
				},
				"-e",
				"HOME=/tmp",
				{
					"value": "espressif/idf",
					"quoting": "strong"
				},
				"idf.py",
				"build"
			], 
			"presentation": {
				"echo": false,
				"reveal": "always",
				"focus": false,
				"panel": "shared",
				"showReuseMessage": false,
				"clear": true
			}
		},
		{
			"type": "shell",
			"label": "Docker Run test",
			"group": "none",
			"detail": "Run test application in Docker container",
			"command": "docker", 
			"args":[
				"run",
				"--rm",
				"-v",
				{
					"value": "${cwd}:/test-comp",
					"quoting": "strong"
				},
				"-w",
				{
					"value": "/test-comp",
					"quoting": "strong"
				},
				"-e",
				"HOME=/tmp",
				{
					"value": "espressif/idf",
					"quoting": "strong"
				},
				"idf.py",
				"monitor"
			], 
			"presentation": {
				"echo": false,
				"reveal": "always",
				"focus": true,
				"panel": "shared",
				"showReuseMessage": false,
				"clear": true
			}
		},
		{
			"type": "shell",
			"label": "Run interactive Docker contaner",
			"group": {
				"kind": "build",
				"isDefault": true
			},
			"detail": "Run Docker build container in interactive mode",
			"command": "docker", 
			"args":[
				"run",
				"--rm",
				"-v",
				{
					"value": "${cwd}:/test-comp",
					"quoting": "strong"
				},
				"-w",
				{
					"value": "/test-comp",
					"quoting": "strong"
				},
				"-e",
				"HOME=/tmp",
				"-it",
				{
					"value": "espressif/idf",
					"quoting": "strong"
				}
			], 
			"presentation": {
				"echo": false,
				"reveal": "always",
				"focus": true,
				"panel": "new",
				"showReuseMessage": false,
				"clear": true
			}
		}
	]
}
```