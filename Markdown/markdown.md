# Markdown KB

## Mermaid
``` mermaid
flowchart
    intro[Introduction]
    click intro "https://mermaid.js.org/intro/" "Introduction to Mermaid"

    flow[Flowchart]
    click flow "https://mermaid.js.org/syntax/flowchart.html" "Flowchart details"

    intro --- flow
```
If those links don't work:
* [Introduction](https://mermaid.js.org/intro/)
* [Flowchart](https://mermaid.js.org/syntax/flowchart.html)


## Styling Markdown

### This shows nicely in Github, but not Visual Studio Code
> [!NOTE]  
> Highlights information that users should take into account, even when skimming.  
> Use `> [!NOTE]`

> [!TIP]
> Optional information to help a user be more successful.  
> Use `> [!TIP]`

> [!IMPORTANT]  
> Crucial information necessary for users to succeed.  
> Use `> [!IMPORTANT]`

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.  
> Use `> [!WARNING]`

> [!CAUTION]
> Negative potential consequences of an action.  
> Use `> [!CAUTION]`

---

### Also, consider LATEX

Though there are some Github support concerns

And that `\space` makes it really wonky

$${\color{red}Welcome \space \color{lightblue}To \space \color{orange}Markdown}$$