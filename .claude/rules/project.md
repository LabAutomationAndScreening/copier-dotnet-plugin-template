# Project Structure

This project is a Copier template for .NET plugins: class libraries that are built as DLLs and loaded by a host application. The generated repository gets the shared tooling (devcontainer, pre-commit, Claude, CodeRabbit, tasks, CI) and workflows that build and release the plugin. It gets no .NET code or project files. Its CI expects the plugin to target .NET Framework 4.8, and a Release build to gather the files to release in a `Plugin` folder.
