# DSA-LAB6-Daud-Shamaun
#include <iostream>
#include <string>
using namespace std;

struct Book {
    int id;
    string title, author;
};

class Stack {
    int arr[100], top;
public:
    Stack() { top = -1; }
    void push(int id) { if (top < 99) arr[++top] = id; }
    int pop() { return (top >= 0) ? arr[top--] : -1; }
    bool empty() { return top == -1; }
};

class Library {
    Book* books;
    int size, capacity;
    Stack deleted;

public:
    Library(int cap = 100) {
        capacity = cap;
        size = 0;
        books = new Book[capacity];
    }

    ~Library() { delete[] books; }

    void addBook() {
        if (size >= capacity) return;
        cout << "ID: "; cin >> books[size].id;
        cin.ignore();
        cout << "Title: "; getline(cin, books[size].title);
        cout << "Author: "; getline(cin, books[size].author);
        size++;
        cout << "Book added.\n";
    }

    void deleteBook() {
        int id, i;
        cout << "Enter ID to delete: "; cin >> id;
        for (i = 0; i < size; i++) {
            if (books[i].id == id) {
                deleted.push(id);
                for (int j = i; j < size - 1; j++) books[j] = books[j + 1];
                size--;
                cout << "Book deleted.\n";
                return;
            }
        }
        cout << "Book not found.\n";
    }

    void undoDelete() {
        int id = deleted.pop();
        if (id == -1) { cout << "Nothing to undo.\n"; return; }
        if (size >= capacity) return;
        books[size].id = id;
        books[size].title = "Recovered";
        books[size].author = "Recovered";
        size++;
        cout << "Undo complete.\n";
    }

    void searchBook() {
        int id;
        cout << "Enter ID to search: "; cin >> id;
        for (int i = 0; i < size; i++) {
            if (books[i].id == id) {
                cout << "Found: " << books[i].title << " by " << books[i].author << "\n";
                return;
            }
        }
        cout << "Not found.\n";
    }

    void displayBooks() {
        if (size == 0) { cout << "No books.\n"; return; }
        cout << "ID\tTitle\tAuthor\n";
        for (int i = 0; i < size; i++)
            cout << books[i].id << "\t" << books[i].title << "\t" << books[i].author << "\n";
    }

    void menu() {
        int choice;
        do {
            cout << "\n1. Add\n2. Delete\n3. Undo Delete\n4. Search\n5. Display\n0. Exit\nChoice: ";
            cin >> choice;
            switch (choice) {
                case 1: addBook(); break;
                case 2: deleteBook(); break;
                case 3: undoDelete(); break;
                case 4: searchBook(); break;
                case 5: displayBooks(); break;
                case 0: cout << "Goodbye!\n"; break;
                default: cout << "Invalid!\n";
            }
        } while (choice != 0);
    }
};

int main() {
    Library lib;
    lib.menu();
    return 0;
}
