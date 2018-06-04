Hello. Today I've completed many things. I'll continue logging my journey like this each day, I manage to do my code. 
So today, I managed to do something that as a beginner I take as challenging. To explain my situation, I'll explain below.

***
My Challenge: Imagine there are 3 functions; A, B, and C;
You want to call function B in A and C in B but a problem arises. Due to the way you have the functions in a certain order, it limits the ability to leap from function to a one below it.

***
What I did: I initialized Function B before A but defined it after C.
***
My Code:

       int goBack();        
       int exitThis() {

       cout << "Do you wish to exit?" << endl;
       cout << "Type 1 for yes, 2 for no, or 3 to go back to main menu" << endl;
        char answer = getch();
        switch(answer){
    case '1':
        exit (EXIT_FAILURE);
        break;
    case '2':
        exitThis();
    case '3':
        goBack();
        }
        }




       int message()
       {
        cout << "   <-------Main Menu:------->  " << endl;
        Sleep(1000);
        cout << "1. Enter Record" << endl;
        Sleep(1000);
       cout << "2. Read Record" << endl;
        Sleep(1000);
        cout << "3. Exit" << endl;
        Sleep(1000);
        cout << "Please Enter Option: " << endl;
        char keyPressed1 = getch();
        switch(keyPressed1)
         {
         case '1':
        cout << "Hello. You are about to enter a record." << endl;

        break;
    case '2':
        cout << "Hello. You are about to read from the record(s)." << endl;
        break;
    case '3':
        exitThis();

       return 0;
        break;
    }
    }


     int main(){
        cout << "Welcome to the Management System!" << endl;
    Sleep(1000);
    cout << " Presented to you by Ranger Ash" << endl;
    Sleep(1000);
    cout << "      Summer 2018" << endl;
    Sleep(1000);

    message();

     }
     int goBack(){
     cout << "Do you want to go to the main menu?" << endl;
     cout << "Type 1 for yes, 2 for no" << endl;
     char maybeBack = getch();
     switch(maybeBack){
     case '1':
     message();
     case '2':
    cout << "Ok.";
    break;
     }
        return 0;
          }
          
***
