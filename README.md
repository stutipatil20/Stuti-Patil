import tkinter as tk
from tkinter import messagebox
import json

# ---------- Save/Load Tasks ----------
def load_tasks():
    try:
        with open("tasks.json", "r") as f:
            return json.load(f)
    except FileNotFoundError:
        return []

def save_tasks():
    with open("tasks.json", "w") as f:
        json.dump(tasks, f)

# ---------- Core Functions ----------
def update_listbox():
    listbox.delete(0, tk.END)
    for i, task in enumerate(tasks):
        if task['done']:
            listbox.insert(tk.END, f"✔ {task['task']}")
        else:
            listbox.insert(tk.END, task['task'])

def show_message(text, color="#007BFF"):
    status_label.config(text=text, fg=color)
    root.after(2000, lambda: status_label.config(text=""))  # clears message after 2 seconds

def add_task():
    task_text = entry.get().strip()
    if task_text == "":
        messagebox.showwarning("Empty Input", "Please enter a task!")
        return
    tasks.append({"task": task_text, "done": False})
    entry.delete(0, tk.END)
    update_listbox()
    save_tasks()
    show_message("✅ Task added successfully!", "#28A745")

def delete_task():
    try:
        index = listbox.curselection()[0]
        task_name = tasks[index]['task']
        del tasks[index]
        update_listbox()
        save_tasks()
        show_message(f"🗑️ '{task_name}' deleted successfully!", "#DC3545")
    except:
        messagebox.showwarning("No Selection", "Please select a task to delete!")

def mark_done():
    try:
        index = listbox.curselection()[0]
        tasks[index]['done'] = not tasks[index]['done']
        update_listbox()
        save_tasks()
        if tasks[index]['done']:
            show_message(f"✔ '{tasks[index]['task']}' marked as done!", "#28A745")
        else:
            show_message(f"↩️ '{tasks[index]['task']}' marked as not done!", "#007BFF")
    except:
        messagebox.showwarning("No Selection", "Please select a task to mark as done!")

def clear_all():
    if messagebox.askyesno("Clear All", "Do you really want to delete all tasks?"):
        tasks.clear()
        update_listbox()
        save_tasks()
        show_message("❌ All tasks cleared!", "#6C757D")

def update_task():
    try:
        index = listbox.curselection()[0]
        old_task = tasks[index]['task']
        new_task = entry.get().strip()

        if new_task == "":
            messagebox.showwarning("Empty Input", "Please enter the updated task!")
            return

        tasks[index]['task'] = new_task
        tasks[index]['done'] = False
        entry.delete(0, tk.END)
        update_listbox()
        save_tasks()
        show_message(f"✏️ Task updated: '{old_task}' → '{new_task}'", "#007BFF")
    except IndexError:
        messagebox.showwarning("No Selection", "Please select a task to update!")

# ---------- Hover Effect ----------
def on_enter(e):
    e.widget['background'] = e.widget.hover_bg

def on_leave(e):
    e.widget['background'] = e.widget.default_bg

# ---------- Main Window ----------
root = tk.Tk()
root.title("💼 Elegant To-Do List App")
root.geometry("480x660")
root.config(bg="#F7F9FB")

tasks = load_tasks()

# ---------- Heading ----------
heading = tk.Label(root, text="📝 My To-Do List", font=("Helvetica", 22, "bold"), bg="#F7F9FB", fg="#2E4374")
heading.pack(pady=20)

# ---------- Entry Box ----------
entry_frame = tk.Frame(root, bg="#F7F9FB")
entry_frame.pack()

entry = tk.Entry(entry_frame, width=28, font=("Arial", 14), bd=2, relief="flat", highlightthickness=2, highlightbackground="#2E4374")
entry.grid(row=0, column=0, padx=5)

add_btn = tk.Button(entry_frame, text="Add +", font=("Arial", 12, "bold"), width=8, bg="#2E4374", fg="white", relief="flat", command=add_task)
add_btn.grid(row=0, column=1, padx=5)

add_btn.default_bg = "#2E4374"
add_btn.hover_bg = "#415F91"
add_btn.bind("<Enter>", on_enter)
add_btn.bind("<Leave>", on_leave)

# ---------- Listbox ----------
list_frame = tk.Frame(root, bg="#F7F9FB")
list_frame.pack(pady=15)

scrollbar = tk.Scrollbar(list_frame)
scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

listbox = tk.Listbox(
    list_frame, width=40, height=15, font=("Arial", 13), bd=0,
    bg="#E9EEF6", fg="#1E1E1E", selectbackground="#B8C6E0",
    activestyle="none", yscrollcommand=scrollbar.set
)
listbox.pack(padx=10)
scrollbar.config(command=listbox.yview)

# ---------- Buttons ----------
btn_frame = tk.Frame(root, bg="#F7F9FB")
btn_frame.pack(pady=15)

def create_button(text, command, color, hover_color):
    btn = tk.Button(btn_frame, text=text, font=("Arial", 12, "bold"), width=18, bg=color, fg="white", relief="flat", command=command)
    btn.pack(pady=6)
    btn.default_bg = color
    btn.hover_bg = hover_color
    btn.bind("<Enter>", on_enter)
    btn.bind("<Leave>", on_leave)
    return btn

# Multi-color formal button theme
mark_btn = create_button("✔ Mark Done", mark_done, "#4CAF50", "#45A049")       # Green
update_btn = create_button("✏️ Update Task", update_task, "#007BFF", "#0069D9")  # Blue
delete_btn = create_button("🗑 Delete Task", delete_task, "#DC3545", "#C82333")  # Red
clear_btn = create_button("❌ Clear All", clear_all, "#6C757D", "#5A6268")       # Grey

# ---------- Status Message Label ----------
status_label = tk.Label(root, text="", font=("Arial", 11, "italic"), bg="#F7F9FB")
status_label.pack(pady=5)

# ---------- Footer ----------
footer = tk.Label(root, text="Made with 💙 in Python", font=("Arial", 10, "italic"), bg="#F7F9FB", fg="#2E4374")
footer.pack(side=tk.BOTTOM, pady=10)

# ---------- Start ----------
update_listbox()
root.mainloop()
