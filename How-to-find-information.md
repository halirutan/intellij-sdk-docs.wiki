# How on earth do I find information about certain features?

One common problem with the IntelliJ SDK is to find information about how you can use/extend/mimic certain features or behaviors. Since knowing how to help yourself is more important than simply getting the information, here are some examples.

## Is there a way to control where cursor stops?

> I don't know what the proper terminology is here. I have a custom language and you can navigate by groups of text with Ctrl-Left and Ctrl-Right, and it automatically stops on the `.` character, which I want, but I'd also like it to stop on `$`. This also applies to the "expand selection" thing with Ctrl-W (by default).
Would this be controlled by ASTBlock?

1. Ensure you are running [IDEA in "internal mode"](https://rider-support.jetbrains.com/hc/en-us/articles/207327910-How-to-run-JetBrains-Rider-in-Internal-Mode). That is, go to "Help | Edit Custom Properties" and paste `idea.is.internal=true`. Save it and restart IDEA
2. Go to "Tools | Internal Actions | UI Debugger"
3. In the UI Debugger use the tab "Actions
4. In your main editor, use Ctrl+Right/Left and see that the action called is `com.intellij.openapi.editor.actions.NextWordAction`. Now we have a clue that if an extension is available, it might contain the word "word"
5. Open your `plugin.xml`, open a new extension bracked and type `word`
6. The first hit in the autocompletion box is `wordBoundaryFilter`
7. Navigate to `com.intellij.openapi.editor.actions.WordBoundaryFilter` and find that it might what you are seeking.