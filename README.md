#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name;
    int age;
    long long voterID;

    cout << "Enter your name: ";
    getline(cin, name);

    cout << "Enter your age: ";
    cin >> age;

    if (age >= 18)
    {
        cout << "You are eligible to vote." << endl;

        cout << "Enter your Voter ID number: ";
        cin >> voterID;

        cout << "\n----- VOTER DETAILS -----" << endl;
        cout << "Name     : " << name << endl;
        cout << "Age      : " << age << endl;
        cout << "Voter ID : " << voterID << endl;
        cout << "Status   : Eligible to Vote" << endl;
    }
    else
    {
        cout << "Sorry, you are not eligible to vote." << endl;
        cout << "You must be at least 18 years old." << endl;
    }

    return 0;
}
