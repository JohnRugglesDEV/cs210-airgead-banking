# Airgead Banking

**C++17 · Southern New Hampshire University · CS 210**

How much of a balance comes from deposits, and how much from interest? This console application prints two annual reports, one with recurring deposits and one without. Each shows the closing balance and interest earned that year.

## Build and run

From the directory containing all three source files, use a C++17 compiler such as GCC.

```bash
g++ -std=c++17 -O2 main.cpp InvestmentCalculator.cpp -o AirgeadBanking
./AirgeadBanking
```

In Windows PowerShell with MinGW installed, use the same build command and run `.\AirgeadBanking.exe`.

## Check the results

Enter the starting balance, monthly deposit, annual percentage rate and number of years in that order. Enter 12 for 12%.

| Inputs | Without deposits | With deposits | What this checks |
| --- | ---: | ---: | --- |
| 1000, 50, 0, 1 | $1,000.00 | $1,600.00 | Twelve deposits with no interest |
| 1000, 0, 12, 1 | $1,126.83 | $1,126.83 | Monthly compounding with identical cash flows |

The second case earns $126.83 in interest. Both reports should agree because the monthly deposit is zero.

## How it works

[main.cpp](main.cpp) validates input, prints the reports and prompts for another run. [InvestmentCalculator.h](InvestmentCalculator.h) defines the interface. [InvestmentCalculator.cpp](InvestmentCalculator.cpp) adds each monthly deposit **before** calculating interest, so the first deposit earns twelve months of interest in year one.

## What I Did Well
I did particularly well with the structure and readability of the code. I used separate functions and classes to keep calculations and display logic organized, which made debugging and updates much easier. I also added clear prompts and formatted output tables that make the results user-friendly and professional-looking. My focus on input validation and logical flow helped ensure that the program runs smoothly and provides accurate results.

## Where I Could Improve
If I were to enhance this project, I would add input persistence (saving and loading user data) and possibly graphical output, such as charts that display balance growth over time. These improvements would make the program more engaging and user-friendly. I could also improve efficiency slightly by optimizing the loop structure that handles yearly calculations and by adding exception handling to make the program more secure against invalid input.

## Most Challenging Code
The most challenging part of the project was getting the compound interest formula to work correctly while also accounting for the timing of monthly deposits. I initially had small discrepancies in totals, but I resolved this by breaking the calculation into smaller, testable pieces and verifying the math at each step. Debugging tools in my IDE and resources like C++ documentation and Stack Overflow were invaluable in tracking down rounding issues and logic errors.

## Transferable Skills
From this project, I gained strong experience in modular design, object-oriented programming, and mathematical modeling using C++. These skills are directly transferable to other projects that involve data processing, financial modeling, or simulation. I also improved my ability to write clean, maintainable code — something I’ll apply across all future programming tasks.

## Maintainability, Readability, and Adaptability
I focused heavily on making the program readable by using consistent indentation, clear variable names, and in-line comments to explain key sections of code. The logic is organized into functions and classes that make the program easy to maintain or expand, such as by adding new financial features or switching to another output format like CSV or JSON. This modular design ensures that anyone viewing or using my code can quickly understand and adapt it.

