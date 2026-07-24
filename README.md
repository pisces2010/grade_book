student_data = {
    'id1':{'name':'Ali' , 'class':'VIII' , 'subject':'english, art, algebra'},
    'id2':{'name':'Sara' , 'class':'VIII' , 'subject':'english, art, algebra'},
    'id3':{'name':'Mhanoor' , 'class':'VIII' , 'subject':'english, coding, art'},
    'id4':{'name':'Jake' , 'class':'VIII' , 'subject':'english, coding, art'},
    'id5':{'name':'Affan' , 'class':'VIII' , 'subject':'english, art, algebra'}
        }
print("Original Record:",student_data)
marks = [97, 78,86, 80, 73]

count = 0
for average,details in student_data:
   avg = count/len(student_data)
   exit()


print("The highest Scorer:",marks[0])
print("The lowest Scorer:",marks[-1])

choice =input("Enter the student id :")

student = student_data.get('name',"Not Found")

print("=== The Grade Book ===")
print("Marks Obtained:",marks)
print("Total:",count)
print("Overall Average",avg)
print("The Highest Score:",marks[0])
print("The Lowest Score",marks[-1])
print("============================================")
