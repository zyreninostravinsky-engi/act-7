import tkinter as tk
from tkinter import messagebox, ttk


class LibraryManagementSystem:
    def __init__(self, root):
        self.root = root
        self.root.title("Library Management System")
        self.root.geometry("850x650")

        self.books = []

        self.build_gui()

    # ---------- GUI ----------
    def build_gui(self):
        title = tk.Label(
            self.root,
            text="Library Management System",
            font=("Arial", 20, "bold"),
            fg="darkblue"
        )
        title.pack(pady=10)

        form_frame = tk.Frame(self.root)
        form_frame.pack(pady=10)

        self.labels = [
            "Book Title",
            "Book ID",
            "Author",
            "Genre",
            "Published Year",
            "Price",
            "Quantity",
            "Status"
        ]

        self.entries = []

        for i, label in enumerate(self.labels):
            tk.Label(
                form_frame,
                text=label + ":",
                width=18,
                anchor="w",
                font=("Arial", 10, "bold")
            ).grid(row=i, column=0, padx=10, pady=5)

            entry = tk.Entry(form_frame, width=40)
            entry.grid(row=i, column=1, padx=10, pady=5)

            self.entries.append(entry)

        # Insert Position
        tk.Label(
            form_frame,
            text="Insert Position:",
            width=18,
            anchor="w",
            font=("Arial", 10, "bold")
        ).grid(row=len(self.labels), column=0, padx=10, pady=5)

        self.position_entry = tk.Entry(form_frame, width=40)
        self.position_entry.grid(row=len(self.labels), column=1, padx=10, pady=5)

        # Buttons
        button_frame = tk.Frame(self.root)
        button_frame.pack(pady=15)

        tk.Button(
            button_frame,
            text="Add Book",
            bg="green",
            fg="white",
            width=15,
            command=self.add_book
        ).grid(row=0, column=0, padx=10)

        tk.Button(
            button_frame,
            text="Insert Book",
            bg="purple",
            fg="white",
            width=15,
            command=self.insert_book
        ).grid(row=0, column=1, padx=10)

        tk.Button(
            button_frame,
            text="Remove Book",
            bg="red",
            fg="white",
            width=15,
            command=self.remove_book
        ).grid(row=0, column=2, padx=10)

        tk.Button(
            button_frame,
            text="Clear Fields",
            bg="blue",
            fg="white",
            width=15,
            command=self.clear_fields
        ).grid(row=0, column=3, padx=10)

        # Table Display
        table_frame = tk.Frame(self.root)
        table_frame.pack(pady=10)

        columns = (
            "Book ID",
            "Title",
            "Author",
            "Genre",
            "Year",
            "Price",
            "Quantity",
            "Status"
        )

        self.tree = ttk.Treeview(
            table_frame,
            columns=columns,
            show="headings",
            height=15
        )

        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=100)

        self.tree.pack(side=tk.LEFT)

        scrollbar = ttk.Scrollbar(
            table_frame,
            orient="vertical",
            command=self.tree.yview
        )

        self.tree.configure(yscroll=scrollbar.set)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

        # Status Bar
        self.status_bar = tk.Label(
            self.root,
            text="Total Books: 0",
            bd=1,
            relief=tk.SUNKEN,
            anchor="w"
        )

        self.status_bar.pack(fill="x", side="bottom")

    # ---------- VALIDATION ----------
    def get_book_data(self):
        try:
            data = [e.get().strip() for e in self.entries]

            if not all(data):
                raise ValueError("All fields are required!")

            # Published Year Validation
            year = data[4]

            if not year.isdigit():
                raise ValueError("Published Year must be numeric")

            year = int(year)

            if year < 1900 or year > 2026:
                raise ValueError("Published Year must be between 1900 and 2026")

            # Price Validation
            try:
                price = float(data[5])

                if price <= 0:
                    raise ValueError

            except:
                raise ValueError("Price must be a positive number")

            # Quantity Validation
            if not data[6].isdigit():
                raise ValueError("Quantity must be numeric")

            quantity = int(data[6])

            if quantity < 0:
                raise ValueError("Quantity cannot be negative")

            book = {
                "title": data[0],
                "id": data[1],
                "author": data[2],
                "genre": data[3],
                "year": year,
                "price": price,
                "quantity": quantity,
                "status": data[7]
            }

            return book

        except Exception as e:
            messagebox.showerror("Error", str(e))
            return None

    # ---------- FUNCTIONS ----------
    def add_book(self):
        try:
            book = self.get_book_data()

            if book:
                self.books.append(book)
                self.update_display()
                self.clear_fields()

        except Exception as e:
            messagebox.showerror("Error", str(e))

    def insert_book(self):
        try:
            book = self.get_book_data()

            if not book:
                return

            pos = int(self.position_entry.get())

            if pos < 0 or pos > len(self.books):
                raise IndexError("Invalid position")

            self.books.insert(pos, book)

            self.update_display()
            self.clear_fields()

        except ValueError:
            messagebox.showerror("Error", "Position must be numeric")

        except Exception as e:
            messagebox.showerror("Error", str(e))

    def remove_book(self):
        try:
            book_id = self.entries[1].get().strip()

            if not book_id:
                raise ValueError("Enter Book ID to remove")

            for b in self.books:
                if b["id"] == book_id:
                    self.books.remove(b)
                    self.update_display()
                    self.clear_fields()
                    return

            raise LookupError("Book not found")

        except Exception as e:
            messagebox.showerror("Error", str(e))

    def update_display(self):
        try:
            # Clear table
            for row in self.tree.get_children():
                self.tree.delete(row)

            # Insert updated data
            for b in self.books:
                self.tree.insert("", tk.END, values=(
                    b["id"],
                    b["title"],
                    b["author"],
                    b["genre"],
                    b["year"],
                    b["price"],
                    b["quantity"],
                    b["status"]
                ))

            self.status_bar.config(
                text=f"Total Books: {len(self.books)}"
            )

        except Exception as e:
            messagebox.showerror("Error", str(e))

    def clear_fields(self):
        try:
            for e in self.entries:
                e.delete(0, tk.END)

            self.position_entry.delete(0, tk.END)

        except Exception as e:
            messagebox.showerror("Error", str(e))


# ---------- RUN APP ----------
if __name__ == "__main__":
    root = tk.Tk()
    app = LibraryManagementSystem(root)
    root.mainloop()
