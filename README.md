#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <cstdlib>
#include <algorithm>
#include <limits>

using namespace std;

//публичный класс
class CatPublic {
private:
    static int count;

public:
    string name;
    string breed;
    double weight;
    int ageMonths;

    CatPublic() : name(""), breed(""), weight(0), ageMonths(0) { count++; } конструкторы по умолчанию
    CatPublic(string n, string b, double w, int am) : name(n), breed(b), weight(w), ageMonths(am) { count++; } конструкторы с параметрами 
    CatPublic(const CatPublic& other) : name(other.name), breed(other.breed), weight(other.weight), ageMonths(other.ageMonths) { count++; } конструктор копирования 
    ~CatPublic() { count--; } деструктор 

    static int getCount() { return count; }
    int getFullYears() const { return ageMonths / 12; }

    void show() const {
        cout << name << "  " << breed << "  " << weight << "кг  " << ageMonths << "мес  (" << getFullYears() << " лет)" << endl;
    }
};

//приватный класс
class CatPrivate {
private:
    static int count;
    string name;
    string breed;
    double weight;
    int ageMonths;

public:
    CatPrivate() : name(""), breed(""), weight(0), ageMonths(0) { count++; }
    CatPrivate(string n, string b, double w, int am) : name(n), breed(b), weight(w), ageMonths(am) { count++; }
    CatPrivate(const CatPrivate& other) : name(other.name), breed(other.breed), weight(other.weight), ageMonths(other.ageMonths) { count++; }
    ~CatPrivate() { count--; } деструктор 

    static int getCount() { return count; }

    void set_name(string n) { name = n; }
    void set_breed(string b) { breed = b; }
    void set_weight(double w) { weight = w; }
    void set_ageMonths(int am) { ageMonths = am; }

    string get_name() const { return name; }
    string get_breed() const { return breed; }
    double get_weight() const { return weight; }
    int get_ageMonths() const { return ageMonths; }

    int getFullYears() const { return ageMonths / 12; }

    void show() const {
        cout << name << "  " << breed << "  " << weight << "кг  " << ageMonths << "мес  (" << getFullYears() << " лет)" << endl;
    }
};

int CatPublic::count = 0;
int CatPrivate::count = 0;

//функции для сравнения
bool cmpNamePublic(const CatPublic& a, const CatPublic& b) { return a.name < b.name; }
bool cmpNamePrivate(const CatPrivate& a, const CatPrivate& b) { return a.get_name() < b.get_name(); }

//MODIFY функции
void modify_object(CatPrivate& cat, double newWeight) { cat.set_weight(newWeight); }
void try_to_modify_object(CatPrivate cat, double newWeight) { cat.set_weight(newWeight); cat.show(); }

int main() {
    setlocale(LC_ALL, "RUS");

    cout << "ЧАСТЬ 1: КОНСТРУКТОРЫ" << endl;

    // Создаём файл
    ofstream f1("кошки.txt");
    f1 << "Мурка,Сиамская,3.5,24\n"
        << "Барсик,Дворовая,5.2,60\n"
        << "Рыжик,Персидская,4.8,36\n"
        << "Снежка,Британская,6.1,132\n"
        << "Тимофей,Мейн-кун,7.5,48\n";
    f1.close();

    // Статические объекты
    vector<CatPublic> pub;
    vector<CatPrivate> priv;

    ifstream f2("кошки.txt");
    string line;
    while (getline(f2, line)) {
        int p1 = line.find(',');
        int p2 = line.find(',', p1 + 1);
        int p3 = line.find(',', p2 + 1);

        string n = line.substr(0, p1);
        string b = line.substr(p1 + 1, p2 - p1 - 1);
        double w = atof(line.substr(p2 + 1, p3 - p2 - 1).c_str());
        int am = atoi(line.substr(p3 + 1).c_str());

        pub.push_back(CatPublic(n, b, w, am)); 
        priv.push_back(CatPrivate(n, b, w, am));
    }
    f2.close();

    cout << "Количество объектов: " << CatPublic::getCount() << endl;

    cout << "\nЧАСТЬ 2: ФУНКЦИИ MODIFY" << endl;

    CatPrivate test("ТестКот", "Тестовая", 4.0, 24);
    cout << "Исходный объект: "; test.show();

    try_to_modify_object(test, 5.0);
    cout << "После try_to_modify: "; test.show();

    modify_object(test, 5.0);
    cout << "После modify: "; test.show();

    cout << "\nЧАСТЬ 3: ФАЙЛ И МАССИВ" << endl;

    cout << "Загружено кошек: " << pub.size() << endl;
    for (int i = 0; i < pub.size(); i++) pub[i].show();

    double minWeight; int minYears;
    cout << "\nВведите минимальный вес (кг): "; cin >> minWeight;
    cout << "Введите минимальный возраст (лет): "; cin >> minYears;

    vector<CatPublic> sorted = pub;
    sort(sorted.begin(), sorted.end(), cmpNamePublic);

    cout << "\nа) Список в алфавитном порядке:" << endl;
    for (int i = 0; i < sorted.size(); i++) sorted[i].show();

    cout << "\nб) Кошки с весом > " << minWeight << " кг:" << endl;
    for (int i = 0; i < pub.size(); i++)
        if (pub[i].weight > minWeight) pub[i].show();

    cout << "\nв) Кошки старше " << minYears << " лет:" << endl;
    for (int i = 0; i < pub.size(); i++)
        if (pub[i].getFullYears() > minYears) pub[i].show();

    cout << "\nЧАСТЬ 4: ДИНАМИЧЕСКИЕ ОБЪЕКТЫ (new/delete)" << endl;

    vector<CatPrivate*> dynCats;
    ifstream f3("кошки.txt");
    while (getline(f3, line)) {
        int p1 = line.find(',');
        int p2 = line.find(',', p1 + 1);
        int p3 = line.find(',', p2 + 1);

        string n = line.substr(0, p1);
        string b = line.substr(p1 + 1, p2 - p1 - 1);
        double w = atof(line.substr(p2 + 1, p3 - p2 - 1).c_str());
        int am = atoi(line.substr(p3 + 1).c_str());

        dynCats.push_back(new CatPrivate(n, b, w, am)); конструктор с параметром 
    }
    f3.close();

    cout << "Создано динамических объектов: " << dynCats.size() << endl;
    for (int i = 0; i < dynCats.size(); i++) dynCats[i]->show();

    cout << "\nЧАСТЬ 5: ОЧИСТКА ПАМЯТИ" << endl;
    for (int i = 0; i < dynCats.size(); i++) delete dynCats[i];
    dynCats.clear();

    cout << "Финальное количество объектов: " << CatPrivate::getCount() << endl;

    return 0;
}
