EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.
4.Use malloc to allocate memory for n subjects. Each subject has a name (array of characters) and marks (integer).

5.If memory allocation fails (i.e., the pointer s is NULL), display an error message and exit the program.

6.Input the details of each subject

7.Use a for loop to read the name and marks of each subject using scanf. For each subject, store the name as a string and marks as an integer in the dynamically allocated memory.

8.Display the details of each subject

9.Use another for loop to print the name and marks of each subject.

10.Free the allocated memory

11.After all operations are done, call free(s) to release the dynamically allocated memory.

12.Return from the main function

13.End the program by returning 0.

Program:
~~~
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char subject[50];
    int marks;
}Student;

int main() {
    int n;
    scanf("%d", &n);

    Student *students = (Student *)malloc(n * sizeof(Student));

    for (int i = 0; i < n; i++) {
        scanf("%s", students[i].subject);
        scanf("%d", &students[i].marks);
    }

    for (int i = 0; i < n; i++) {
        printf("%s  %d\n", students[i].subject, students[i].marks);
    }

    free(students);

    return 0;
}
~~~




Output:

<img width="394" height="266" alt="725357634-1ef6f0ac-2c96-4203-925e-1aba3c054ef6" src="https://github.com/user-attachments/assets/96b9e646-2beb-4624-8a9e-2ab23594c8c2" />







Result:
Thus, the program is verified successfully
