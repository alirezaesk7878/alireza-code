# alireza-code # frist code 
def check_triangle():
    angle1 = float(input("زاویه اول را وارد کنید: "))
    angle2 = float(input("زاویه دوم را وارد کنید: "))
    angle3 = float(input("زاویه سوم را وارد کنید: "))

    if angle1 + angle2 + angle3 == 180:
        print("مثلث است")
    else:
        print("مثلث نیست")

check_triangle()

