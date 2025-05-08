# Macro Format Guide

Denbun Macros can be written in the following formats:

- **Markdown** (chat-friendly, suitable for AI prompts)
- **JSON** (structured, ideal for tool integration)
- **YAML** (lightweight data exchange)

---

## 📘 Basic Markdown Syntax

A typical Denbun Macro written in Markdown format looks like this:
~~~
#Denbun_Label:{
  Section:{
    Key1=Value;
    Key2=Value;
  };
}
~~~


This format supports **nested sections**, **key-value pairs**, and can **omit spaces or line breaks** when appropriate. It is designed to be human-readable and AI-friendly.

---

## 🧪 Experimental Prompt: Defining Denbun Macros in Gemini

The following prompt was tested with **Gemini 2.5 Flash** to define the Denbun Macro structure:

> First, I would like to define the following data structure as a “Denbun Macro.”  
> This data structure is hierarchical, and nesting is allowed.  
> Also, since it is a structured format, spaces and line breaks can be omitted when appropriate.
>
> ```
> #Denbun_Label:{
>   SectionName:{
>     Topic1=Content;
>     Topic2=Content;
>   };
> }
> ```
>
> Please remember this as the structural format for Denbun Macros.  
> In the future, when I say “Denbun Macro” and provide content in this structure, I would like you to interpret it accordingly.

### ✅ Gemini 2.5 Flash's Response:

> Okay, I understand. I have memorized the "Denbun Macro" structure you provided.  
> From now on, when you use the term "Denbun Macro" and provide content in that format, I will interpret it accordingly.  
> Is there anything else I can help you with?

This confirms that **Gemini 2.5 Flash successfully recognizes and remembers** the Denbun Macro format, and can apply it in subsequent interactions.
---
> ⚠️ Note about Gemini memory:
>
> While Gemini 2.5 Flash may respond as if it has "memorized" a macro structure, this does not guarantee persistent memory across sessions. 
> To ensure consistent behavior, always paste the macro again in new threads.

---

More test results across different AI platforms will be added in future updates.