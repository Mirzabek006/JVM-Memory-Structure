# JVM-Memory-Structure
🔷 JVM Memory Structure (JVM xotira tuzilmasi)

JVM — bu Java dasturini ishga tushiradigan virtual muhit. Java dasturi ishlaganda, JVM xotirani 5 ta asosiy qismga bo'ladi:

Uyum

Usul maydoni

Stek

Mahalliy usul maydoni

Kompyuter registrlari

1️⃣ Heap (Eng muhim qism)

📌 Barcha obyektlar shu yerda

Student s = new Student();

Bu yerda:

new Student()→ Heap ga joylandi

sesa Stack'da (manzil)

Heap xususiyatlari:

Barcha mavzular uchun umumiy

Eng katta xotira qismi

Garbage Collector shu yerda ishlaydi

Obyektlar va massivlar shu yerda

Heap ichki bo'linishi:

Yosh avlod

Eski avlod

Jannat

Garbage Collector eski ishlatilmayotgan obyektlarni tozalaydi.

2️⃣ Metod maydoni

📌 Klasslar haqidagi ma'lumotlar soni

Bu yerda:

Sinf nomi

Metodlar

Statik o'quvchilar

Konstantlar

Masalan:

class Student {
    static String school = "IT School";
}

schoolo'zgaruvchisi Method Area da sud.

Xususiyatlari:

Barcha mavzular uchun umumiy

Class yuklanganda to'ldiriladi

Java 8 va keyin Metaspace deb nomlangan

3️⃣ Stack

📌 Har bir thread uchun alohida Stack mavjud

Stack ichida:

Metod chaqiruvlari

Mahalliy o'quvchilar

Obyektlar (reference)

Misol:

public void test() {
    int a = 10;
}

Bu yerda:

aStack da saqlandi

Agar:

Student s = new Student();

s→ Stack

new Student()→ Uyum

Stack xususiyatlari:

Har bir thread uchun alohida

Tez ishlaydi

LIFO (Oxirgi kirgan birinchi chiqqan)

Method tugasa, xotira avtomatik tozalanadi

Agar Stack to'lsa:

StackOverflowError
4️⃣ Mahalliy metodlar hududi

📌 Java interfeysidagi (C, C++) metodlar shu yerda ishlaydi

Masalan:

JNI (Java mahalliy interfeysi)

Operatsion tizim bilan ishlash

Java ba'zi tizim funktsiyalarini C/C++ orqali ishga tushirish.

Bu metodlar uchun ajratilgan xotira — Native Method Area.

5️⃣ Kompyuter registrlari (Dastur hisoblagichi)

📌 Har bir mavzu uchun alohida

Bu yerda:

Qaysi qurilma bajarilayotganini ko' hozir

Oddiy qilib:
👉 JVM qaysi qatorni ishlatayotganini eslab turadi.

Thread almashganda:

Kompyuter registrini saqlash joyi to'xtaganinieslab qoladi.

🔥 Eng muhim farqlar
Qism	Nima saqlaydi	Kim uchun
Uyum	Obyektlar	Barcha mavzular
Stek	Mahalliy o'quvchilar	Har bir ip
Usul maydoni	Sinf ma'lumotlari	Barcha mavzular
Mahalliy hudud	C/C++ usullari	Barcha mavzular
Kompyuter registri	Bajarilayotgan qator	Har bir ip
💥 Real misol bilan tushuntiraman
public class Main {
    static int x = 5;


    public static void main(String[] args) {
        int a = 10;
        Student s = new Student();
    }
}
Qayerga joylanadi?

x→ Usul maydoni

a→ Stack

s→ Stek (ma'lumotnoma)

new Student()→ Uyum

asosiy usul → Stack freym

🎯 Qisqacha eslab qolish formulasi

🟢 Heap → Obyektlar

🟣 Usul sohasi → Sinf ma'lumotlari

🟡 Stack → Lokal o'zgaruvchilar

🔴 Mahalliy → C/C++

🔵 PC → Qaysi qator ishlayapti
