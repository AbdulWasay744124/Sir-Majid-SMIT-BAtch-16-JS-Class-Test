# Sir-Majid-SMIT-BAtch-16-JS-Class-Test
Class Test
// SEC 1

1. b 
2. c 
3. undefined
4. find
5. findindex

// SEC 2

1. 2,4,6,8
2. 15
3. 6

//SEC 4 

let students = [
  { name: 'Ali', marks: 80 },
  { name: 'Sara', marks: 45 },
  { name: 'Ahmed', marks: 70 }
];

// 1. Get passing students (assuming passing marks >= 50)
let passingStudents = students.filter(student => student.marks >= 50);
console.log(passingStudents);

// 2. Extract only names
let studentNames = students.map(student => student.name);
console.log(studentNames);

// 3. Calculate total marks
let totalMarks = students.reduce((total, student) => total + student.marks, 0);
console.log(totalMarks);
 
