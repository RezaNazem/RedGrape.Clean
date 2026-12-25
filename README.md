## RedGrape Clean Architecture Template

The RedGrape Clean Architecture Template helps you create a new project following the Clean Architecture principles.

### Jump right into building new project

```cs
dotnet new install RedGrape.Templates::1.1.2
```

After installing RedGrape.Templates, to ensure everything is set up correctly, run this command in the command prompt

```cs
dotnet new --list
```

You should see this project in the list of dotnet projects.

```cs
RedGrape Template of clean Artitechture       RedGrape.Clean              [C#]        RedGrape/Template
```

Now you can create your project with a name of your choice.

```cs
dotnet new RedGrape.Clean -n MyProject
```

### Restore and build locally

To restore and build the template package locally:

```cs
dotnet restore working/RedGrape.Templates.csproj
dotnet build working/RedGrape.Templates.csproj
```

To build the full template solution:

```cs
dotnet build working/content/RedGrape.Clean.Template/RedGrape.sln
```
