# project2[project2.c](https://github.com/user-attachments/files/24895371/project2.c)
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>  

/* run this program using the console pauser or add your own getch, system("pause") or input loop */

int currentaccount=0;
char firstname[100]="",lastname[100]="";
char cardnumberentered[17];
char destinationcardnumber[17];
char cardnumber[17]="";
int cardnumberequality=0;
int accountID=0;
int pin=0,newpin,passwordentered;
int balance=0,amount;
int transactions[10];
int transactiontype[10];
int transactioncount = 0;
int cvv2=0,cvv2ofentry;
int expirationmonth=0,expirationyear=0;
int expirationmonthofarrival,expirationyearofarrival;
int codecounting;
int choice;
    
int checkcardpassword(){
    int t,d;
    for(codecounting=1;codecounting<=3;codecounting++){
    	printf("Enter yor PIN:");
        scanf("%d",&passwordentered);
        t = passwordentered;
        d = 0;
        while(t>0){
            d=d+1;
            t=t/10;
        }
        if(d!=4){
            printf("The password must be 4 digits.\n");
            if(codecounting==3){
            	printf("You made many mistakes. the program ended.\n");
            	return 0;
			}
			continue;
        }
        
        if(pin == passwordentered){
            return 1;
        }
        else{
            printf("The password is incorrect.\n");
        }
        if(codecounting==3){
            printf("You made many mistakes the program ended.");
            return 0;
        }
    }
    return 1;
}

int checkcardnumber(){
    printf("Enter card number:");
    scanf("%s",cardnumberentered);
    cardnumberequality = 1;
    for(int i=0;i<16;i++){
        if(cardnumberentered[i]!=cardnumber[i]){
            cardnumberequality = 0;
            break;
        }
    }
    if(cardnumberequality==0){
        printf("\n There is no active account for the card number entered\n");
        return 0;
    }
    return 1; 
}

int checkcardinformation(){
    printf("\nEnter CVV2:");
    scanf("%d",&cvv2ofentry);
    printf("\nEnter card expiration month:");
    scanf("%d",&expirationmonthofarrival);
    printf("\nEnter card expiration year:");
    scanf("%d",&expirationyearofarrival);
    
    cardnumberequality=1;
    if(expirationmonthofarrival!=expirationmonth||expirationyearofarrival!=expirationyear||cvv2ofentry!=cvv2){
        cardnumberequality = 0;
    }
    if(cardnumberequality==0){
        printf("\nThe card information entered is incorrect\n");
        return 0;
    }
    return 1;
}
    
void showMenu(){
    printf("\t \t Select service type\n");
    printf("1.Account details \t\t\t");
    printf("2.Desposit\n");
    printf("3.Withdrawal \t\t\t\t");
    printf("4.Found transfer\n");
    printf("5.Buy recharge \t\t\t\t");
    printf("6.Show last 10 transactions\n");
    printf("7.Change password \t\t\t");
    printf("8.Exit\n\n");
}

int choices(){
    printf("Please enter the desired amount\n");
    printf("1.50,000\n");
    printf("2.100,000\n");
    printf("3.200,000\n");
    printf("4.500,000\n");
    printf("5.1,000,000\n");
    printf("6.Enteramount:");
    scanf("%d",&choice);
    switch (choice){
        case 1:
            amount = 50000;
            break;
        case 2:
            amount = 100000;
            break;
        case 3:
            amount = 200000;
            break;
        case 4:
            amount = 500000;
            break;
        case 5:
            amount = 1000000;
            break;
        case 6:
            scanf("%d",&amount);
            break;
        default:
            printf("\n The desired option was not found\n");
            amount = 0;    
    }
    return amount;
}

void displayaccountinformation(){
    if(currentaccount==0){
        printf("\nNo active account found\n");
        printf("Please recheck bank account\n");
    }
    else{
        printf("\nAn active bank account.\n");
        printf("First Name:%s\n",firstname);
        printf("Last Name:%s\n",lastname);
        printf("Balance:%d\n",balance);
        printf("Card Number:%s\n",cardnumber);
        printf("Accont ID:%d\n",accountID);
        printf("Pin:%d\n",pin);
        printf("CVV2:%d\n",cvv2);
        printf("Expiration Month:%d\n",expirationmonth);
        printf("Expiration Year:%d\n",expirationyear);
        printf("Account satatus:Active\n");       
    }
}
void deposit(){
    if(currentaccount==0){
        printf("No active account found\n");
        printf("Please recheck bank account\n");
    }
    else{
        int amount = choices();
        if(amount<=0){
            printf("The amount must be greater than zero\n");
        }
        else{
            balance = balance + amount;
            if(transactioncount<10){
                transactions[transactioncount]= amount;
                transactiontype[transactioncount]= 1;
                transactioncount++;
            }
            else{
                for(int i=0;i<9;i++){
                    transactions[i]=transactions[i+1];
                    transactiontype[i]=transactiontype[i+1];
                }
                transactions[9]= amount;
                transactiontype[9]= 1;
            }
            printf("The operation was successful\n");
            printf("Current balance=%d\n",balance);
        }
    }
}

void withdraw(){
    if(currentaccount==0){
        printf("No active account found\n");
        printf("Please recheck bank account\n");
    }
    else{
        int amount = choices();
        if(amount<=0){
            printf("The amount must be greater than zero\n");
        }
        else if(amount>1000000){
            printf("ATM usage restriction\n");
        }
        else if(balance-amount<20000){
            printf("Your account balance is not sufficient\n");
        }
        else{
            balance = balance - amount;
            if(transactioncount<10){
                transactions[transactioncount]= -amount;
                transactiontype[transactioncount]= 2;
                transactioncount++;
            }
            else{
                for(int i=0;i<9;i++){
                    transactions[i]=transactions[i+1];
                    transactiontype[i]=transactiontype[i+1];
                }
                transactions[9]= -amount;
                transactiontype[9]= 2;
            }
            printf("The operation was successful\n");
            printf("Current balance=%d\n",balance);
        }
    }
}

void cardtocard(){
    if(currentaccount==0){
        printf("No active account found\n");
        printf("Plese create bank account\n");    
    }
    else{
        if(checkcardnumber() && checkcardinformation()){
            printf("\nEnter destination card number:");
            scanf("%s",destinationcardnumber);
            printf("\nEnter the amount:");
            scanf("%d",&amount);
            if(amount<=0){
                printf("The amount must be grater than the zero\n");    
            }
            else if(amount>10000000){
                printf("ATM usage restriction\n");
            }
            else if(balance-amount<20000){
                printf("Your account balance is not sufficient\n");
            }
            else{
                balance=balance-amount;
                if(transactioncount<10){
                    transactions[transactioncount]= -amount;
                    transactiontype[transactioncount]= 3;
                    transactioncount++;
                }
                else{
                    for(int i=0;i<9;i++){
                        transactions[i]=transactions[i+1];
                        transactiontype[i]=transactiontype[i+1];
                    }
                    transactions[9]= -amount;
                    transactiontype[9]= 3;
                }  
                printf("The operation was successful\n");
                printf("Current balance=%d\n",balance);
            }
        }
    }
}

void buycharge(){
    if(currentaccount==0){
        printf("No active account found\n");
        printf("Plese create bank account\n");    
    }
    else{
        if(checkcardnumber() && checkcardinformation()){
            int phonenumber;
            printf("Please enter the desired phonenumber:");
            scanf("%d",&phonenumber);
            printf("\n Select the charge amount\n");
            printf("1.10,000\n");
            printf("2.20,000\n");
            printf("3.50,000\n");
            printf("4.Desired amount\n");
            scanf("%d",&choice);
            switch(choice){
                case 1:
                    amount = 10000;
                    break;
                case 2:
                    amount = 20000;
                    break;
                case 3:
                    amount = 50000;
                    break;
                case 4:
                    scanf("%d",&amount);
                    break;
                default:
                    printf("\n The desired option was not found\n");
                    amount =0;
            }
            if(amount<=0){
                printf("The amount must be grater than the zero\n");    
            }
            else if(amount>10000000){
                printf("ATM usage restriction\n");
            }
            else if(balance-amount<20000){
                printf("Your account balance is not sufficient\n");
            }
            else{
                balance = balance - amount;
            if(transactioncount<10){
                transactions[transactioncount]= -amount;
                transactiontype[transactioncount]= 4;
                transactioncount++;
            }
            else{
                for(int i=0;i<9;i++){
                    transactions[i]=transactions[i+1];
                    transactiontype[i]=transactiontype[i+1];
                }
                transactions[9]= -amount;
                transactiontype[9]= 4;
            }
            printf("The operation was successful\n");
            printf("Current balance=%d\n",balance);
            }
		}
    }
}

void checkBalance(){
    if(currentaccount==0){
        printf("No active account found\n");
        printf("Plese recheck bank account\n");    
    }
    else{
    	
    	int enteredID;
        printf("Enter Account ID: ");
        scanf("%d", &enteredID);

        if (enteredID != accountID) {
            printf("Invalid Account ID\n");
        }
        else{
            printf("First Name: %s\n",firstname);
            printf("Last Name: %s\n",lastname);
            printf("Balance: %d\n",balance);
            int start = 0;
            if(transactioncount>10){
                start = transactioncount - 10;
            }
            printf("\nLast transactions:\n");
            for(int i=start;i<transactioncount;i++){
                switch(transactiontype[i]){
                    case 1:
                        printf("Deposit: +%d\n",transactions[i]);
                        break;
                    case 2:
                        printf("Withdrawal: -%d\n",-transactions[i]);
                        break;
                    case 3:
                        printf("Transfer: -%d\n",-transactions[i]);
                        break;
                    case 4:
                        printf("Recharge: -%d\n",-transactions[i]);
                        break;    
                }
            }
		}
    }
}

void changPIN(){
    if(currentaccount==0){
        printf("No active account found\n");
        printf("Plese recheck bank account\n");    
    }
    else{
        printf("\nEnter new pin:");
        scanf("%d",&newpin);
        if(newpin==pin){
            printf("\nThe new pin cannot be the same as the previous password \n");
        }
        else{
            int d,t;
            d = 0;
            t = newpin;
            while(t>0){
                t = t/10;
                d++;
            }
            if(d!=4){  
                printf("The new pin must be 4 digits.\n");
            }
            else{
                pin = newpin;
                printf("Your pin has been changed successfully.\n");
            }
        }
    }
}

void creatAccount(){

    int initialbalance;

    printf("Enter First Name:\n");
    scanf("%s", firstname);
    
    printf("Enter Last Name:\n");
    scanf("%s", lastname);

    printf("Enter Initial Balance:\n");
    scanf("%d", &initialbalance);
    
    if(initialbalance<0){
        printf("inventory is invalid.\n");
        return 0;
    }
        balance = initialbalance;
        currentaccount = 1;
        for(int i=0;i<10;i++){
        	transactions[i] = 0;
            transactiontype[i] = 0;
        }
        transactioncount = 0;
        
        srand(time(NULL));
        accountID = rand() % 900000 + 100000;
        printf("Account ID:%d",accountID);
        sprintf(cardnumber,"6104");
        for(int i=4;i<16;i++)
            cardnumber[i] = rand()%10+'0';
     
        cardnumber[16] = '\0';
        pin = rand()%9000 + 1000;
        cvv2 = rand()%9000 + 1000;
        expirationmonth = rand()%12+1;
        expirationyear = rand()%10+2025;
        printf("account created successfully.\n");
        printf("Account status: Active\n");
        currentaccount = 1;
}

void logout(){
    currentaccount = 0;
}


int main(int argc, char *argv[]) {
    int c;
    printf("\t\t\t\t Welcome to code star ATM\n");
    printf("1.Please insert your card and then press the number.\n");
    printf("2.Please create an account if you dont have one.\n");
    printf("Please select the desired option:");
    scanf("%d",&c);
    
    if(c==1){
        strcpy(firstname,"Mahdi");
        strcpy(lastname,"Nazari");
        strcpy(cardnumber,"6104337768982221");
        accountID = 623543;
        currentaccount = 1;
        balance = 500000;
        expirationmonth = 12;
        expirationyear = 2026;
        cvv2 = 3432;
        pin = 1234;  
        
        printf("Enter your PIN: ");
        if(!checkcardpassword())
            return 0;
            
            for(int i=0;i<10;i++){
            	transactions[i] = 0;
            	transactiontype[i] = 0;
			}
			transactioncount = 0;
			
        while(1){
            showMenu();
            scanf("%d",&choice);
            switch(choice){
                case 1:
                    displayaccountinformation();
                    break;
                case 2:
                    deposit();
                    break;
                case 3:
                    withdraw();
                    break;
                case 4:
                    cardtocard();
                    break;
                case 5:
                    buycharge();
                    break;
                case 6:
                    checkBalance();
                    break;
                case 7:
                    changPIN();
                    break;
                case 8:
                	logout();
                    printf("\nThank you for using code star ATM\n");
                    printf("Goodbye\n");
                    return 0;
                default:
                    printf("The desired option is not defined.\n");
            }
        }
    }
    else if(c==2){
        creatAccount();
        while(1){
            showMenu();
            scanf("%d",&choice);
            switch(choice){
                case 1:
                    displayaccountinformation();
                    break;
                case 2:
                    deposit();
                    break;
                case 3:
                    withdraw();
                    break;
                case 4:
                    cardtocard();
                    break;
                case 5:
                    buycharge();
                    break;
                case 6:
                    checkBalance();
                    break;
                case 7:
                    changPIN();
                    break;
                case 8:
                	logout();
                    printf("\n Thank you for using code star ATM\n");
                    printf("Goodbye\n");
                    return 0;
                default:
                    printf("The desired option is not defined.\n");
            }
        }
    }
    else{
        printf("The desired option was not found");
        return 0;
    }
    return 0;
}
