from datetime import datetime
import os
import subprocess
import sys
import tkinter as tk
from tkinter import ttk
import numpy as np
import pandas as pd

# 1. Dataset of Job Applications
job_database = {
    "Job Title": [
        "SSC MTS (Multi-Tasking Staff)",
        "SSC GD Constable",
        "SSC CHSL (10+2 Level)",
        "Railway Group D",
        "UPSC Civil Services (IAS/IPS)",
        "Software Engineer Trainee",
        "Banking Exam (SBI PO)",
    ],
    "Category": [
        "Central Govt",
        "Defence / Security",
        "Central Govt",
        "Railways",
        "Civil Services",
        "IT / Tech",
        "Banking",
    ],
    "Min Age": [18, 18, 18, 18, 21, 18, 21],
    "Max Age": [25, 23, 27, 33, 32, 28, 30],
    "Required Qualification": [
        "10th Standard",
        "10th Standard",
        "12th Standard",
        "10th Standard",
        "Degree Required",
        "Degree Required",
        "Degree Required",
    ],
    "Specific Degree": [
        "Any",
        "Any",
        "Any",
        "Any",
        "Any Degree",
        "B.Tech / BE / BCA",
        "Any Degree",
    ],
    "Min 10th %": [50, 50, 50, 50, 50, 60, 50],
    "Min 12th %": [0, 0, 50, 0, 50, 60, 50],
    "Opening Date": [
        "01-07-2026",
        "05-09-2026",
        "12-08-2026",
        "10-06-2026",
        "04-02-2026",
        "10-06-2026",
        "01-07-2026",
    ],
    "Closing Date": [
        "30-08-2026",
        "10-10-2026",
        "15-09-2026",
        "15-07-2026",
        "27-02-2026",
        "30-08-2026",
        "31-08-2026",
    ],
    "Apply Link": [
        "https://ssc.gov.in",
        "https://ssc.gov.in",
        "https://ssc.gov.in",
        "https://indianrailways.gov.in",
        "https://upsconline.nic.in",
        "https://careers.example.com/software-engineer",
        "https://ibps.in",
    ],
}

df = pd.DataFrame(job_database)


# Helper function to open URL directly in Google Chrome
def open_in_chrome(url):
    if sys.platform == "win32":
        # Windows Chrome Paths
        chrome_paths = [
            r"C:\Program Files\Google\Chrome\Application\chrome.exe",
            r"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe",
            os.path.expanduser(
                r"~\AppData\Local\Google\Chrome\Application\chrome.exe"
            ),
        ]
        opened = False
        for path in chrome_paths:
            if os.path.exists(path):
                subprocess.Popen([path, url])
                opened = True
                break
        if not opened:
            # Fallback to default browser if Chrome executable is not in standard paths
            import webbrowser

            webbrowser.open_new_tab(url)
    elif sys.platform == "darwin":  # macOS
        subprocess.Popen(["open", "-a", "Google Chrome", url])
    else:  # Linux
        try:
            subprocess.Popen(["google-chrome", url])
        except FileNotFoundError:
            import webbrowser

            webbrowser.open_new_tab(url)


# Helper function to convert date string into Python date object
def parse_date(date_str):
    return datetime.strptime(date_str, "%d-%m-%Y").date()


# 2. Strict Search Engine
def find_jobs():
    try:
        user_age = int(age_entry.get())
        user_10th = float(tenth_entry.get())
        user_12th = float(twelfth_entry.get())
        user_edu = edu_combobox.get()

        # Clear output display
        display_text.config(state="normal")
        display_text.delete("1.0", tk.END)

        # Condition 1: Age verification
        age_mask = np.logical_and(
            df["Min Age"].values <= user_age, user_age <= df["Max Age"].values
        )

        # Condition 2: Percentage check
        tenth_mask = df["Min 10th %"].values <= user_10th
        twelfth_mask = df["Min 12th %"].values <= user_12th

        # Condition 3: Qualification Check
        if user_edu == "10th Standard":
            edu_mask = df["Required Qualification"] == "10th Standard"
        elif user_edu == "12th Standard":
            edu_mask = (df["Required Qualification"] == "12th Standard") | (
                df["Required Qualification"] == "10th Standard"
            )
        else:
            degree_specific = df["Specific Degree"].str.contains(
                user_edu, case=False, regex=False
            ) | df["Specific Degree"].str.contains("Any", case=False)

            edu_mask = (
                (df["Required Qualification"] == "Degree Required")
                & degree_specific
            ) | (df["Required Qualification"].isin(["10th Standard", "12th Standard"]))

        # Apply final combined mask
        final_mask = age_mask & tenth_mask & twelfth_mask & edu_mask
        filtered_df = df[final_mask].copy()

        if filtered_df.empty:
            display_text.insert(
                tk.END,
                "No matching job applications found for your criteria.\n",
            )
            display_text.config(state="disabled")
            return

        today = datetime.now().date()

        open_jobs = []
        closed_jobs = []

        for _, row in filtered_df.iterrows():
            open_d = parse_date(row["Opening Date"])
            close_d = parse_date(row["Closing Date"])

            if open_d <= today <= close_d:
                open_jobs.append(row)
            else:
                closed_jobs.append(row)

        # Function to render aligned blocks
        def render_table_block(title, jobs_list, header_tag):
            display_text.insert(tk.END, f"\n=== {title} ===\n\n", header_tag)

            if not jobs_list:
                display_text.insert(
                    tk.END, "  No applications in this status.\n\n"
                )
                return

            # Column formatting
            fmt = "{:<32} {:<18} {:<18} {:<10} {:<13} {:<13} "
            header_str = fmt.format(
                "Job Title",
                "Category",
                "Qualification",
                "Age",
                "Opening Date",
                "Closing Date",
            )
            display_text.insert(
                tk.END, header_str + "Apply Link\n", "table_header"
            )
            display_text.insert(tk.END, "-" * 135 + "\n")

            for idx, item in enumerate(jobs_list):
                row_str = fmt.format(
                    item["Job Title"][:30],
                    item["Category"][:16],
                    item["Required Qualification"][:16],
                    f"{item['Min Age']}-{item['Max Age']}",
                    item["Opening Date"],
                    item["Closing Date"],
                )
                display_text.insert(tk.END, row_str, "black_text")

                # Format Apply Link in Blue
                link_url = item["Apply Link"]
                tag_name = f"link_{header_tag}_{idx}_{id(item)}"
                display_text.insert(tk.END, link_url + "\n", ("blue_link", tag_name))

                # Bind single click to open explicitly in Chrome
                display_text.tag_bind(
                    tag_name,
                    "<Button-1>",
                    lambda e, url=link_url: open_in_chrome(url),
                )
                display_text.tag_bind(
                    tag_name,
                    "<Enter>",
                    lambda e: display_text.config(cursor="hand2"),
                )
                display_text.tag_bind(
                    tag_name,
                    "<Leave>",
                    lambda e: display_text.config(cursor="xterm"),
                )

            display_text.insert(tk.END, "\n")

        # Render Currently Open Block
        render_table_block(
            "🟢 CURRENTLY OPEN APPLICATIONS", open_jobs, "open_section"
        )

        # Render Closed Applications Block
        render_table_block("🔴 CLOSED APPLICATIONS", closed_jobs, "closed_section")

        display_text.config(state="disabled")

    except ValueError:
        display_text.config(state="normal")
        display_text.delete("1.0", tk.END)
        display_text.insert(
            tk.END, "Please enter valid numbers for Age and Marks."
        )
        display_text.config(state="disabled")


# 3. GUI Window
root = tk.Tk()
root.title("Job Application Eligibility Portal")
root.geometry("1180x620")

# Form Inputs Section
form_frame = ttk.LabelFrame(root, text=" Candidate Details ", padding=15)
form_frame.pack(fill="x", padx=15, pady=10)

ttk.Label(form_frame, text="Age:").grid(row=0, column=0, padx=5, pady=5)
age_entry = ttk.Entry(form_frame, width=15)
age_entry.insert(0, "18")
age_entry.grid(row=0, column=1, padx=5, pady=5)

ttk.Label(form_frame, text="10th Marks (%):").grid(
    row=0, column=2, padx=5, pady=5
)
tenth_entry = ttk.Entry(form_frame, width=15)
tenth_entry.insert(0, "75")
tenth_entry.grid(row=0, column=3, padx=5, pady=5)

ttk.Label(form_frame, text="Highest Education Level:").grid(
    row=1, column=0, padx=5, pady=5
)
edu_combobox = ttk.Combobox(
    form_frame,
    values=[
        "10th Standard",
        "12th Standard",
        "B.Tech",
        "BE",
        "BCA",
        "BSc",
        "B.Com",
        "MCA",
    ],
    width=13,
)
edu_combobox.set("10th Standard")
edu_combobox.grid(row=1, column=1, padx=5, pady=5)

ttk.Label(form_frame, text="12th Marks (%):").grid(
    row=1, column=2, padx=5, pady=5
)
twelfth_entry = ttk.Entry(form_frame, width=15)
twelfth_entry.insert(0, "75")
twelfth_entry.grid(row=1, column=3, padx=5, pady=5)

btn = ttk.Button(form_frame, text="Search Job Applications", command=find_jobs)
btn.grid(row=2, column=0, columnspan=4, pady=10)

# Output Table Frame
output_frame = ttk.LabelFrame(root, text=" Application Results ", padding=10)
output_frame.pack(fill="both", expand=True, padx=15, pady=5)

scroll_y = ttk.Scrollbar(output_frame, orient="vertical")
scroll_x = ttk.Scrollbar(output_frame, orient="horizontal")

display_text = tk.Text(
    output_frame,
    font=("Consolas", 10),
    wrap="none",
    yscrollcommand=scroll_y.set,
    xscrollcommand=scroll_x.set,
)

# Scrollbar bindings
scroll_y.config(command=display_text.yview)
scroll_x.config(command=display_text.xview)

scroll_y.pack(side="right", fill="y")
scroll_x.pack(side="bottom", fill="x")
display_text.pack(side="left", fill="both", expand=True)

# Text Tag Styling
display_text.tag_configure(
    "open_section", foreground="green", font=("Consolas", 12, "bold")
)
display_text.tag_configure(
    "closed_section", foreground="red", font=("Consolas", 12, "bold")
)
display_text.tag_configure(
    "table_header", foreground="black", font=("Consolas", 10, "bold")
)
display_text.tag_configure("black_text", foreground="black")
display_text.tag_configure("blue_link", foreground="blue", underline=True)

# Run Application
root.mainloop()
