# Oxygen Sample Plugin

A minimal [Oxygen XML Editor](https://www.oxygenxml.com/) workspace plugin that
demonstrates how to intercept text as it is typed in the Author (visual)
editing mode. While typing, it replaces `y` with `z` and `q` with `w`.

## How it works

- `WorkspaceAccessImpl` is a `WorkspaceAccessPluginExtension` that listens for
  editors being opened. When an editor's current page is an Author page
  (`WSAuthorEditorPage`), it installs a custom `AuthorDocumentFilter` on the
  document controller.
- `CharactersFilter` extends `AuthorDocumentFilter` and overrides
  `insertText`, rewriting inserted text (`y` → `z`, `q` → `w`) before
  delegating to the filter bypass.

## Requirements

- Java 17
- Maven
- Oxygen XML Editor/Author (for installing and testing the plugin)

## Building

From the command line:

```
mvn clean package
```

From Eclipse: right-click the project, **Run As** > **Maven Install**.

The packaged plugin archive is produced at:

```
target/oxygen-sample-plugin-0.0.1-SNAPSHOT-plugin.jar
```

## Installing

Extract the contents of the packaged jar into the `plugins` directory of your
Oxygen installation:

```
[Oxygen-Install-Dir]/plugins
```

Restart Oxygen XML Editor/Author for the plugin to be loaded.

## Project layout

```
pom.xml                 Maven build configuration
assembly.xml            Maven Assembly descriptor used to package the plugin
plugin.xml              Oxygen plugin descriptor (id, extension class, runtime)
src/main/java/com/oxygenxml/sample/
  WorkspaceAccessImpl.java   Plugin entry point, installs the document filter
  CharactersFilter.java      Document filter that rewrites typed characters
```
