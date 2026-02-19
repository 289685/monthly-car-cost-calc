#include <iostream>
using namespace std;
int main() {
    double lp, i, g, o, t, m;
    // Ask user for the monthly loan payment cost
    cout<<"what is the monthly cost of the loan payment "; 
    cin>>lp;
    // Ask user for the monthly loan payment cost
    cout<<"what is the monthly cost of insurance ";
    cin>>i;
    // Ask user for the monthly gas cost
    cout<<"what is the monthly cost of gas ";
    cin>>g;
    // Ask user for the monthly oil cost
    cout<<"what is the monthly cost of oil ";
    cin>>o;
    // Ask user for the monthly tire cost
    cout<<"what is the monthly cost of tires ";
    cin>>t;
    // Ask user for the monthly maintenance cost
    cout<<"what is the monthly cost of maintenance ";
    cin>>m;
    // Calculate total monthly cost by adding all expenses together
    double total = lp + i + g + o + t + m;
    // Display the total monthly cost to the user
    cout << "your total monthly cost for your car is " << total;
    return 0;
}
