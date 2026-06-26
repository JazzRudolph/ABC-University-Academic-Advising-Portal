# ABC University Academic Advising Portal
### CS 300: Data Structures and Algorithms Portfolio Artifact

## Project Overview
The core problem solved in this course was designing and implementing a high-performance command-line software tool for academic advisors at ABC University (ABCU). The advisors required a system capable of parsing a dense curriculum raw data file, validating formatting constraints, organizing information efficiently, and allowing instant lookups of course titles and their respective prerequisites. To ensure maximum operational efficiency, the application was designed around a **Binary Search Tree (BST)** data structure to handle large-scale data ingestion and automated alphanumeric sorting natively.

---

## Reflections & Competency Evaluation

### 1. Problem Approach & Structural Importance
My approach to this problem began with a systematic layout phase in Project One, assessing three foundational memory structures: Vectors, Hash Tables, and Binary Search Trees. Understanding data structures is vital for modern software engineering because selecting an improper container impacts program scalability and memory efficiency. While a Hash Table offers rapid $O(1)$ search lookups, it possesses zero natural ordering. Printing an alphabetical catalog from a Hash Table forces a costly $O(n \log n)$ secondary array extraction and sort. A Binary Search Tree balances both needs flawlessly—maintaining a clean logarithmic $O(\log n)$ lookup speed while dynamically sorting items upon insertion so they can be read sequentially via an In-Order traversal in linear $O(n)$ time.

### 2. Overcoming Architectural Roadblocks
A major technical roadblock encountered during development was configuring the local IDE toolchain environment and compiler path setups, which triggered index workspace anomalies. I overcame these environment limitations by pivoting to manual diagnostic protocols—verifying C/C++ build systems, checking toolchain properties directly, and utilizing direct system-level file stream exports to safeguard code integrity. On the algorithmic side, handling messy formatting strings like trailing carriage return characters (`\r`) from data file rows initially caused duplicate entry mismatches. I resolved this by building a custom token sanitization subroutine (`cleanToken`) to ensure clean string comparisons.

### 3. Impact on Software Design Frameworks
This project has greatly expanded my perspective on software design by reinforcing the importance of "planning before programming." Mapping out algorithmic processes via formal pseudocode blueprints and performing granular Big O line-by-line runtime analyses before writing a single line of C++ code ensured the implementation phase was intentional, structured, and highly optimized.

### 4. Evolutionary Development Practices
My development philosophy has matured significantly regarding maintainability, readability, and adaptable architectures. Instead of relying on rigid, monolithic codebases or third-party header requirements like external CSV parsers, I designed a self-contained, modular file reader that utilizes standard library vectors and string streams. Applying explicit naming conventions, decoupling structural classes, wrapping dynamic heap allocations cleanly with safe memory destructors, and writing comprehensive inline documentation ensures that this software remains easy to read, test, and scale for future engineers.
