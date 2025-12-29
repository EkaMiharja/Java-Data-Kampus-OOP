# Student Data Program (Java)

A simple Java console application designed to allow users to input and display student data using Object-Oriented Programming (OOP) principles. This project is structured specifically for beginners to practice fundamental Java concepts.

---

## 📚 Learning Objectives

- ✅ Understand basic OOP concepts (Classes, Objects, and Constructors)
- ✅ Practice creating and using multiple objects
- ✅ Learn to organize data using classes with attributes
- ✅ Display formatted data using class methods

---

## ✨ Key Features

- **Multiple Objects**: Creates and manages multiple student objects
- **Object Storage**: Stores student information efficiently within objects
- **Structured Output**: Displays all stored data in a clean, readable format
- **Clean Code**: Written with simplicity to facilitate the learning process

---

## 🏗️ Program Structure

### 1. Class: `datasekolah`
Acts as the blueprint for student data with the following attributes:

- `nama` - Full Name
- `nim` - Student ID Number
- `prodi` - Study Program
- `jurusan` - Department

### 2. Constructor
Used to initialize student attributes when a new object is instantiated:

```java
datasekolah(String nama, String nim, String prodi, String jurusan)
```

### 3. Method: `tampildata()`
A specific method used to print student details to the terminal.

### 4. Main Method
The main program workflow includes:

1. Creating multiple student objects with hardcoded data
2. Calling the `tampildata()` method on each object
3. Displaying all student data in a formatted manner

---

## 🚀 How to Run

### Prerequisites
- **Java Development Kit (JDK)** installed on your system

### Steps

1. **Clone or download this repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/Java-Data-Kampus-OOP.git
   cd Java-Data-Kampus-OOP
   ```

2. **Open Terminal or Command Prompt** in the project folder

3. **Compile the program:**
   ```bash
   javac datasekolah.java
   ```

4. **Run the program:**
   ```bash
   java datasekolah
   ```

5. **View the output** displayed in the terminal

---

## 📝 Example Output

When you run the program, you'll see output for multiple students:

```
==============================================
Nama          : Eka Miharja
NIM           : 3201234567890001
Prodi         : Teknik Multimedia dan Jaringan
Jurusan       : Teknik Informatika
==============================================
==============================================
Nama          : Fathir Diaz
NIM           : 3201234567890001
Prodi         : Teknik Multimedia dan Jaringan
Jurusan       : Teknik Informatika
==============================================
... (and more students)
```

---

## 📌 Notes

- The program currently uses hardcoded student data (defined in the code)
- Data is stored in memory (RAM), meaning it will be lost once the program is closed
- Developed strictly for educational purposes to demonstrate OOP concepts
- Future enhancements could include user input using the `Scanner` class

---

## 🎯 Difficulty Level

**Beginner** – Ideal for students or learners just starting their journey with Java programming.

---

## 👨‍💻 Author

**Eka Miharja**

---

## 📄 License

This project is open source and available for educational purposes.
