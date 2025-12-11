def task1():
    a = int(input("Введіть перше число: "))
    b = int(input("Введіть друге число: "))
    start = min(a, b) + 1
    end = max(a, b)
    sum_odd = sum(x for x in range(start, end) if x % 2 != 0)
    print("Сума непарних чисел між числами:", sum_odd)

def task2():
    text = input("Введіть рядок: ")
    upper_count = sum(1 for c in text if c.isupper())
    lower_count = sum(1 for c in text if c.islower())
    print("Великих літер:", upper_count)
    print("Малих літер:", lower_count)

def task3():
    num = int(input("Введіть число: "))
    if num % 3 == 0 and num % 5 == 0:
        print("Так")
    else:
        print("Ні")

def task4():
    N = int(input("Введіть число N: "))
    power = 1
    print("Степені двійки, менші за N:")
    while power < N:
        print(power, end=" ")
        power *= 2
    print()  # Перенос рядка

def task5():
    numbers = []
    while True:
        num = float(input("Введіть число (0 для завершення): "))
        if num == 0:
            break
        numbers.append(num)
    if numbers:
        avg = sum(numbers) / len(numbers)
        product = 1
        for n in numbers:
            if n > avg:
                product *= n
        print("Добуток чисел більших за середнє:", product)
    else:
        print("Числа не введені.")


    choice = input("Оберіть завдання (0-5): ")

    if choice == "1":
        task1()
    elif choice == "2":
        task2()
    elif choice == "3":
        task3()
    elif choice == "4":
        task4()
    elif choice == "5":
        task5()
    elif choice == "0":
        print("Вихід з програми.")
        break
    else:
        print("Невірний вибір. Спробуйте ще раз.")
