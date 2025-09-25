# Campus-Course-Records-Manager-CCRM-
import java.util.*;

class Course {
    String courseId;
    String courseName;
    String facultyAssigned;
    List<String> enrolledStudents = new ArrayList<>();

    Course(String id, String name) {
        this.courseId = id;
        this.courseName = name;
    }
}

class Student {
    String studentId;
    String name;
    Map<String, Integer> grades = new HashMap<>();

    Student(String id, String name) {
        this.studentId = id;
        this.name = name;
    }
}

class Faculty {
    String facultyId;
    String name;
    List<String> assignedCourses = new ArrayList<>();

    Faculty(String id, String name) {
        this.facultyId = id;
        this.name = name;
    }
}

public class CCRM {
    static Scanner sc = new Scanner(System.in);
    static Map<String, Course> courses = new HashMap<>();
    static Map<String, Student> students = new HashMap<>();
    static Map<String, Faculty> faculties = new HashMap<>();

    // -------------------- Admin Functions --------------------
    static void adminMenu() {
        while (true) {
            System.out.println("\n--- Admin Menu ---");
            System.out.println("1. Create Course");
            System.out.println("2. Assign Faculty to Course");
            System.out.println("3. View Reports");
            System.out.println("4. Back");
            int choice = sc.nextInt(); sc.nextLine();
            switch (choice) {
                case 1: createCourse(); break;
                case 2: assignFaculty(); break;
                case 3: viewReports(); break;
                case 4: return;
                default: System.out.println("Invalid choice!");
            }
        }
    }

    static void createCourse() {
        System.out.print("Enter Course ID: ");
        String id = sc.nextLine();
        System.out.print("Enter Course Name: ");
        String name = sc.nextLine();
        courses.put(id, new Course(id, name));
        System.out.println("Course created successfully!");
    }

    static void assignFaculty() {
        System.out.print("Enter Course ID: ");
        String cid = sc.nextLine();
        if (!courses.containsKey(cid)) {
            System.out.println("Course not found!");
            return;
        }
        System.out.print("Enter Faculty ID: ");
        String fid = sc.nextLine();
        System.out.print("Enter Faculty Name: ");
        String fname = sc.nextLine();
        faculties.putIfAbsent(fid, new Faculty(fid, fname));
        faculties.get(fid).assignedCourses.add(cid);
        courses.get(cid).facultyAssigned = fname;
        System.out.println("Faculty assigned successfully!");
    }

    static void viewReports() {
        System.out.println("\n--- Reports ---");
        for (Course c : courses.values()) {
            System.out.println("Course: " + c.courseName + " (" + c.courseId + ")");
            System.out.println("Faculty: " + (c.facultyAssigned != null ? c.facultyAssigned : "Not Assigned"));
            System.out.println("Enrolled Students: " + c.enrolledStudents);
            System.out.println("-------------------");
        }
    }

    // -------------------- Student Functions --------------------
    static void studentMenu() {
        System.out.print("Enter Student ID: ");
        String sid = sc.nextLine();
        System.out.print("Enter Student Name: ");
        String sname = sc.nextLine();
        students.putIfAbsent(sid, new Student(sid, sname));

        while (true) {
            System.out.println("\n--- Student Menu ---");
            System.out.println("1. Enroll in Course");
            System.out.println("2. View Grades");
            System.out.println("3. Back");
            int choice = sc.nextInt(); sc.nextLine();
            switch (choice) {
                case 1: enrollCourse(sid); break;
                case 2: viewGrades(sid); break;
                case 3: return;
                default: System.out.println("Invalid choice!");
            }
        }
    }

    static void enrollCourse(String sid) {
        System.out.println("Available Courses: " + courses.keySet());
        System.out.print("Enter Course ID: ");
        String cid = sc.nextLine();
        if (courses.containsKey(cid)) {
            courses.get(cid).enrolledStudents.add(sid);
            System.out.println("Enrolled successfully!");
        } else {
            System.out.println("Invalid course ID!");
        }
    }

    static void viewGrades(String sid) {
        Student st = students.get(sid);
        if (st.grades.isEmpty()) {
            System.out.println("No grades available yet.");
        } else {
            for (Map.Entry<String, Integer> e : st.grades.entrySet()) {
                System.out.println("Course: " + e.getKey() + " | Grade: " + e.getValue());
            }
        }
    }

    // -------------------- Faculty Functions --------------------
    static void facultyMenu() {
        System.out.print("Enter Faculty ID: ");
        String fid = sc.nextLine();
        if (!faculties.containsKey(fid)) {
            System.out.println("Faculty not found! (Assign via Admin first)");
            return;
        }

        while (true) {
            System.out.println("\n--- Faculty Menu ---");
            System.out.println("1. View Assigned Courses");
            System.out.println("2. Assign Grades");
            System.out.println("3. Back");
            int choice = sc.nextInt(); sc.nextLine();
            switch (choice) {
                case 1: viewAssignedCourses(fid); break;
                case 2: assignGrades(fid); break;
                case 3: return;
                default: System.out.println("Invalid choice!");
            }
        }
    }

    static void viewAssignedCourses(String fid) {
        System.out.println("Assigned Courses: " + faculties.get(fid).assignedCourses);
    }

    static void assignGrades(String fid) {
        viewAssignedCourses(fid);
        System.out.print("Enter Course ID: ");
        String cid = sc.nextLine();
        if (!courses.containsKey(cid)) {
            System.out.println("Invalid Course ID!");
            return;
        }
        System.out.println("Enrolled Students: " + courses.get(cid).enrolledStudents);
        System.out.print("Enter Student ID: ");
        String sid = sc.nextLine();
        if (!students.containsKey(sid)) {
            System.out.println("Student not found!");
            return;
        }
        System.out.print("Enter Grade (0-100): ");
        int grade = sc.nextInt(); sc.nextLine();
        students.get(sid).grades.put(cid, grade);
        System.out.println("Grade assigned successfully!");
    }

    // -------------------- Main --------------------
    public static void main(String[] args) {
        while (true) {
            System.out.println("\n=== Campus Course & Records Manager (CCRM) ===");
            System.out.println("1. Admin");
            System.out.println("2. Faculty");
            System.out.println("3. Student");
            System.out.println("4. Exit");
            int choice = sc.nextInt(); sc.nextLine();
            switch (choice) {
                case 1: adminMenu(); break;
                case 2: facultyMenu(); break;
                case 3: studentMenu(); break;
                case 4: System.out.println("Exiting..."); return;
                default: System.out.println("Invalid choice!");
            }
        }
    }
}
