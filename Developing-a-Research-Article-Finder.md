I created a simple Research Articles Finder to make searching for scientific papers easier. The interface is straightforward, yet it often proves incredibly helpful. Whenever I want to find articles on a specific topic, I use this tool instead of a regular search engine.


<img width="1315" height="628" alt="Screenshot (2)" src="https://github.com/user-attachments/assets/cb6a0c8f-330f-48a1-b424-c4545fa0e78f" />

One feature I particularly like is the ability to specify the number of articles I want to retrieve. This makes the search process much smarter and more focused, allowing me to get exactly what I need without scrolling through irrelevant results.

<img width="1314" height="624" alt="Screenshot (3)" src="https://github.com/user-attachments/assets/bef146a4-8da6-460f-a072-84bbd5387ea0" />

Even though the interface is simple, using it gives me a sense of satisfaction and makes the task of finding research articles more enjoyable. It’s a small tool, but it has become an important part of my workflow.

**Python Code for the Research Article Finder:**
[RAF.txt](https://github.com/user-attachments/files/23010230/RAF.txt)

`import tkinter as tk`
`from tkinter import messagebox, scrolledtext`
`from duckduckgo_search import DDGS`
`import webbrowser`
`import re`

`def search_articles():`
    `query = entry.get().strip()`
    `num_articles = num_entry.get().strip()`

    `if not query:`
        `messagebox.showwarning("Warning", "Please enter a research topic!")`
        `return`

    `if not num_articles.isdigit():`
        `messagebox.showwarning("Warning", "Please enter a valid number of articles (5–1000)!")`
        `return`

    `num_articles = int(num_articles)`
    `if num_articles < 5: num_articles = 5`
    `if num_articles > 1000: num_articles = 1000`

    `# Clear previous results`
    `results_box.delete("1.0", tk.END)`

    `search_phrase = f"{query} research article"`

    `with DDGS() as ddgs:`
        `results = list(ddgs.text(search_phrase, max_results=num_articles))`

    `if results:`
        `for i, r in enumerate(results, 1):`
            `title = r.get("title", "No title")`
            `body = r.get("body", "No abstract available")`
            `href = r.get("href", "")`
            `# Attempt to extract author from body (if exists)`
            `author = "Author info not available"`
            `match = re.search(r"by\s+([A-Za-z\s,]+)", body, re.IGNORECASE)`
            `if match:`
                `author = match.group(1)`

            `results_box.insert(tk.END, f"{i}. {title} | {author} | {href}\n")`
            `results_box.insert(tk.END, f"{body}\n\n")`
            `results_box.insert(tk.END, "-"*120 + "\n\n")`
    `else:`
        `results_box.insert(tk.END, "No research articles found. Try another topic.")`

`def open_link(event):`
    `text = results_box.get(tk.SEL_FIRST, tk.SEL_LAST)`
    `url_match = re.search(r'(https?://\S+)', text)`
    `if url_match:`
        `webbrowser.open(url_match.group(1))`

`# --- GUI Setup ---`
`root = tk.Tk()`
`root.title("Research Article Finder")`
`root.geometry("1000x800")`

`tk.Label(root, text="Enter research topic:", font=("Arial", 13, "bold")).pack(pady=10)`
`entry = tk.Entry(root, width=80, font=("Arial", 12))`
`entry.pack(pady=5)`

`tk.Label(root, text="Number of articles (5–1000):", font=("Arial", 12, "bold")).pack(pady=5)`
`num_entry = tk.Entry(root, width=10, font=("Arial", 12))`
`num_entry.insert(0, "5")`
`num_entry.pack(pady=5)`

`tk.Button(root, text="Search Articles", command=search_articles, font=("Arial", 12, "bold"),`
          `bg="#0078D7", fg="white", relief="flat", padx=10, pady=5).pack(pady=10)`

`tk.Label(root, text="Research Articles:", font=("Arial", 12, "bold")).pack(pady=10)`
`results_box = scrolledtext.ScrolledText(root, width=120, height=35, font=("Consolas", 10), wrap="word")`
`results_box.pack(pady=5)`
`results_box.bind("<Double-Button-1>", open_link)`

`root.mainloop()`
