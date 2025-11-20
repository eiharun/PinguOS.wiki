TODO: Environment setup, etc.

# VSCode Debug Setup

launch.json
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug PinguOS",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/pingukernel.bin",
      "cwd": "${workspaceFolder}",
      "miDebuggerPath": "/usr/bin/gdb",
      "miDebuggerServerAddress": "localhost:1234",
      "stopAtEntry": true,
      "preLaunchTask": "start-qemu-gdb"
    },
    {
      "name": "Tests",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/test/bin/all_tests",
      "cwd": "${workspaceFolder}",
      "miDebuggerPath": "/usr/bin/gdb",
      "MIMode": "gdb",
      "stopAtEntry": false,
      "preLaunchTask": "build-tests"
    }
  ]
}

```

tasks.json
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build-pinguos",
      "type": "shell",
      "command": "make build",
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "build-tests",
      "type": "shell",
      "command": "make test",
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "run",
      "type": "shell",
      "command": "qemu-system-i386 -drive format=raw,file=${workspaceFolder}/build/pingukernel.iso -netdev user,id=net0 -device e1000,netdev=net0 -drive file=disk.img,format=raw,if=ide -trace e1000\\*",
      "dependsOn": "build-pinguos",
      "problemMatcher": []
    },
    {
      "label": "start-qemu-gdb",
      "type": "shell",
      "command": "echo 'QEMU started'; qemu-system-i386 -s -S -drive format=raw,file=${workspaceFolder}/build/pingukernel.iso -drive file=disk.img,format=raw,if=ide",
      "dependsOn": "build-pinugos",
      "isBackground": true,
      "problemMatcher": [
        {
          "pattern": [
            {
              "regexp": ".", 
              "file": 1,
              "location": 2,
              "message": 3
            }
          ],
          "background": {
            "activeOnStart": true,
            "beginsPattern": ".",
            "endsPattern": "QEMU started" 
          }
        }
      ]
    }
  ]
}

```

