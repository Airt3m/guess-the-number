#include <iostream>
#include <string>
#include <vector>
#include <cstdlib>   
#include <ctime>

using namespace std;

int main(){
    vector<int> popitki;
    srand(time(0));
    int random = (rand() %100) + 1;
    
    cout << "Загаданно число от 1 до 100. Угадай)" << endl;
    int predpologenie;
    int k = 0;
    while (random != predpologenie){
        
        cin >> predpologenie;
        cout << "Ваша попытка: " << predpologenie << endl;
        popitki.push_back(predpologenie);
        
        if (predpologenie > random){
            k += 1;
            cout << "Меньше!" << endl;
        }
        if (predpologenie < random){
            k += 1;
            cout << "Больше!" << endl;
        }
        if (predpologenie == random){
            k += 1;
            cout << "Поздравляю! Вы угадали число " << random << " с " << k << " попытки!" << endl;
        }
    }
    for (int i = 0; i < k; ++i) {
        cout << "Ваши попытки: " << popitki[i] << endl;
    }
     
    
}
