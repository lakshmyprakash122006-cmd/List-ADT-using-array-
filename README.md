# List-ADT-using-array-
Data structure practical program
# List ADT using Array

list1 = []

# Insert element
def insert():
    x = int(input("Enter element: "))
    list1.append(x)
    print("Inserted")

# Delete element
def delete():
    x = int(input("Enter element to delete: "))
    if x in list1:
        list1.remove(x)
        print("Deleted")
    else:
        print("Element not found")

# Display list
def display():
    print("List elements:", list1)

while True:
    print("\n1.Insert 2.Delete 3.Display 4.Exit")
    ch = int(input("Enter choice: "))

    if ch == 1:
        insert()
    elif ch == 2:
        delete()
    elif ch == 3:
        display()
    elif ch == 4:
        break
    else:
        print("Invalid choice")
output:
1.Insert 2.Delete 3.Display 4.Exit
Enter choice: 1
Enter element: 10
Inserted

Enter choice: 1
Enter element: 20
Inserted

Enter choice: 3
List elements: [10, 20]
