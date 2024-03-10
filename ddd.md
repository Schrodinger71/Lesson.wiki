```cpp
#include <iostream>
#include <cstring>
#include <string>

using namespace std;

class StringTP {
public:
    static const int MAX_SIZE = 255;
    char data[MAX_SIZE]; // Ìàññèâ ñèìâîëîâ äëÿ õðàíåíèÿ ñòðîêè
    StringTP() // Êîíñòðóêòîð ïî óìîë÷àíèþ
    {
        data[0] = 0;
    }; 
    // Ìåòîäû êëàññà
    int length() const; // Âîçâðàùàåò äëèíó ñòðîêè
    int findSubstring(const char* substring) const; // Èùåò ïîäñòðîêó è âîçâðàùàåò å¸ ïîçèöèþ
    void removeSubstring(const char* substring); // Óäàëÿåò ïîäñòðîêó èç ñòðîêè
    void insertSubstring(const char* substring, int position); // Âñòàâëÿåò ïîäñòðîêó â óêàçàííóþ ïîçèöèþ
    void concatenate(const StringTP& other); // Îáúåäèíÿåò òåêóùóþ ñòðîêó ñ äðóãîé
    void display() const; // Âûâîäèò ñòðîêó íà ýêðàí

    friend istream& operator>>(std::istream& is, StringTP& str); // Ïåðåãðóçêà îïåðàòîðà ââîäà
    friend ostream& operator<<(std::ostream& os, const StringTP& str); // Ïåðåãðóçêà îïåðàòîðà âûâîäà


    StringTP& operator=(const StringTP& other)
    {
        if (this != &other) // Ïðîâåðêà íà ñàìîïðèñâàèâàíèå
        {
            int len = other.length(); // Ïîëó÷àåì äëèíó ñòðîêè â äðóãîì îáúåêòå
            if (len <= MAX_SIZE - 1)
            {
                memcpy(data, other.data, len + 1); // Êîïèðóåì äàííûå èç äðóãîé ñòðîêè â òåêóùóþ, âêëþ÷àÿ çàâåðøàþùèé íóëåâîé ñèìâîë
            }
            else
            {
                memcpy(data, other.data, MAX_SIZE - 1); // Åñëè ñòðîêà â äðóãîì îáúåêòå äëèííåå, îáðåçàåì å¸ äî MAX_SIZE - 1 ñèìâîëîâ
                data[MAX_SIZE - 1] = '\0'; // Óñòàíàâëèâàåì çàâåðøàþùèé íóëåâîé ñèìâîë
            }
        }
        return *this;
    }

    StringTP operator+(const StringTP& other)
    {
        StringTP result = *this; // Ñîçäàåì êîïèþ òåêóùåãî îáúåêòà
        result.concatenate(other); // Âûçûâàåì ìåòîä concatenate äëÿ îáúåäèíåíèÿ ñòðîê
        return result;
    }

    ~StringTP()
    {
        // Îñâîáîæäåíèå ïàìÿòè äëÿ ìàññèâà ñèìâîëîâ data
    }
    
};

//StringTP::StringTP() {
//    data[0] = 0; // Èíèöèàëèçàöèÿ äëèíû ñòðîêè çíà÷åíèåì 0
//}

int StringTP::length() const {
    return static_cast<int>(data[0]); // Âîçâðàùàåò äëèíó ñòðîêè (õðàíèòñÿ â ïåðâîì áàéòå)
}

int StringTP::findSubstring(const char* substring) const {
    const char* result = strstr(data + 1, substring); // Ïîèñê ïîäñòðîêè, íà÷èíàÿ ñî âòîðîãî ñèìâîëà
    if (result == nullptr) {
        return -1; // Ïîäñòðîêà íå íàéäåíà
    }
    return static_cast<int>(result - data); // Âîçâðàùàåò ïîçèöèþ ïîäñòðîêè
}

void StringTP::removeSubstring(const char* substring) {
    int index = findSubstring(substring); // Íàõîäèì ïîçèöèþ ïîäñòðîêè
    if (index != -1) {
        int substringLength = static_cast<int>(strlen(substring));
        memmove(data + index, data + index + substringLength, MAX_SIZE - index - substringLength); // Óäàëÿåì ïîäñòðîêó
        data[0] -= substringLength; // Êîððåêòèðóåì äëèíó ñòðîêè
    }
}

void StringTP::insertSubstring(const char* substring, int position) {
    int substringLength = static_cast<int>(strlen(substring));
    if (position >= 0 && position <= length() && length() + substringLength <= MAX_SIZE) {
        memmove(data + position + substringLength, data + position, MAX_SIZE - position - substringLength); // Âñòàâëÿåì ïîäñòðîêó
        memcpy(data + position, substring, substringLength);
        data[0] += substringLength; // Êîððåêòèðóåì äëèíó ñòðîêè
    }
}

void StringTP::concatenate(const StringTP& other) {
    int totalLength = length() + other.length();
    if (totalLength <= MAX_SIZE) {
        memcpy(data + length() + 1, other.data + 1, other.length()); // Îáúåäèíÿåì ñòðîêè
        data[0] = totalLength; // Êîððåêòèðóåì äëèíó ñòðîêè
    }
}

void StringTP::display() const {
    for (int i = 1; i <= length(); ++i) {
        cout << data[i]; // Âûâîäèì ñèìâîëû ñòðîêè
    }
    cout << endl;
}

istream& operator>>(std::istream& is, StringTP& str) {
    char buffer[StringTP::MAX_SIZE];
    is.ignore(); // Èãíîðèðóåì ïðåäûäóùèé ñèìâîë íîâîé ñòðîêè èëè ïðîáåëà
    is.getline(buffer, StringTP::MAX_SIZE);
    int length = static_cast<int>(strlen(buffer));
    if (length <= StringTP::MAX_SIZE - 1) {
        memcpy(str.data + 1, buffer, length);
        str.data[0] = static_cast<char>(length);
    }
    return is;
}

ostream& operator<<(std::ostream& os, const StringTP& str)
{
    for (int i = 1; i <= str.data[0]; ++i) {
        os << str.data[i]; // Âûâîäèì ñèìâîëû ñòðîêè èç îáúåêòà StringTP â ïîòîê os
    }
    return os;
}


int main() 
{
    setlocale(LC_ALL, "Russian");
    system("Title String Turbo Pascal"); // Óñòàíàâëèâàåì çàãîëîâîê îêíà êîíñîëè

    StringTP myString, str2;
    cout << "myString = ";
    cin >> myString;
    str2 = myString;
    cout << "str2 = " << str2 << endl;
    cout << "myString = " << myString << endl;
    str2.insertSubstring("abc", 2);
    cout << "myString = " << myString << endl;
    cout << "str2 = " << str2 << endl;
    StringTP str3;
    StringTP str4;
    cin >> str3;
    cin >> str4;
    cout << "str3 = " << str3 << endl;
    cout << "str4 = " << str4 << endl;
    StringTP result = str3 + str4;
    cout << "str3 + str4 = " << result << endl;
    result.display();

    int choice;
    //do {
    //    cout << "\n1. Ïîëó÷èòü äëèíó\n";
    //    cout << "2. Íàéòè ïîäñòðîêó\n";
    //    cout << "3. Óäàëèòü ïîäñòðîêó\n";
    //    cout << "4. Âñòàâèòü ïîäñòðîêó\n";
    //    cout << "5. Îáúåäèíèòü ñòðîêè\n";
    //    cout << "6. Îòîáðàçèòü ñòðîêó\n";
    //    cout << "7. Ââåñòè ñòðîêó\n";
    //    cout << "0. Âûéòè\n";
    //    cout << "Ââåäèòå âàø âûáîð: ";
    //    cin >> choice;

    //    switch (choice) {
    //    case 1:
    //        cout << "Äëèíà ñòðîêè: " << myString.length() << endl;
    //        break;
    //    case 2:
    //    {
    //        char substring[StringTP::MAX_SIZE];
    //        cout << "Ââåäèòå ïîäñòðîêó äëÿ ïîèñêà: ";
    //        cin >> substring;
    //        int index = myString.findSubstring(substring);
    //        if (index != -1) {
    //            cout << "Ïîäñòðîêà íàéäåíà â ïîçèöèè: " << index << endl;
    //        }
    //        else {
    //            cout << "Ïîäñòðîêà íå íàéäåíà\n";
    //        }
    //    }
    //    break;
    //    case 3:
    //    {
    //        char substring[StringTP::MAX_SIZE];
    //        cout << "Ââåäèòå ïîäñòðîêó äëÿ óäàëåíèÿ: ";
    //        cin >> substring;
    //        myString.removeSubstring(substring);
    //        cout << "Ïîäñòðîêà óäàëåíà\n";
    //    }
    //    break;
    //    case 4:
    //    {
    //        char substring[StringTP::MAX_SIZE];
    //        int position;
    //        cout << "Ââåäèòå ïîäñòðîêó äëÿ âñòàâêè: ";
    //        cin >> substring;
    //        cout << "Ââåäèòå ïîçèöèþ äëÿ âñòàâêè: ";
    //        cin >> position;
    //        myString.insertSubstring(substring, position);
    //        cout << "Ïîäñòðîêà âñòàâëåíà\n";
    //    }
    //    break;
    //    case 5:
    //    {
    //        StringTP otherString;
    //        cout << "Ââåäèòå ñòðîêó äëÿ îáúåäèíåíèÿ: ";
    //        cin >> otherString;
    //        myString.concatenate(otherString);
    //        cout << "Ñòðîêè îáúåäèíåíû\n";
    //    }
    //    break;
    //    case 6:
    //        cout << "Òåêóùàÿ ñòðîêà: ";
    //        myString.display();
    //        break;
    //    case 7:
    //        cout << "Ââåäèòå ñòðîêó: ";
    //        cin >> myString;
    //        cout << "Ñòðîêà ââåäåíà\n";
    //        break;
    //    case 0:
    //        cout << "Âûõîä...\n";
    //        break;
    //    default:
    //        cout << "Íåâåðíûé âûáîð\n";
    //    }

    //} while (choice != 0);

    return 0;
}
```