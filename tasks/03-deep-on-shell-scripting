# Deep on Shell Scripting

## User Input and Conditions

1- Create a script named welcome.sh that asks the user for their name and city, then prints: Hello [Name], welcome to [City]!

```bash

#!/bin/bash

# Read user name and store it in name variable
read -p "Please enter your Name?" name

# Read user's city and store it in city variable
read -p "Please enter the City?" city

# Prints the message with name and city values
echo "Hello $name, Welcome to $city!"

```
![Welcome message](/tasks/images/03-deep-on-shell-scripting/01-user-inputs.png)

2- Create a script named age.sh that asks for the user's age and prints "You are eligible to vote." if it is 18 or more, and "You are not eligible to vote yet." if it is less.

```bash
#!/bin/bash

# Read user age and store it in age variable
read -p "Please enter your age: " age

# If the age is greater than or equal 18 echo eligible to vote
if [ "$age" -ge 18 ]; then
    echo "You are eligible to vote."

# The age is less than 18
else
    echo "You are not eligible to vote yet."

fi
```
![Age eligibility message](/tasks/images/03-deep-on-shell-scripting/02-user-inputs.png)

3- Update age.sh so that an empty or non-numeric input prints an error message and exits with code 2.

```bash
#!/bin/bash

# Read user age and store it in age variable
read -p "Please enter your age: " age

# Check that the input is a valid number
if [[ ! "$age" =~ ^[0-9]+$ ]]; then
    echo "Error: enter a valid number"
    # Stop the script immediately with exit code 2 (means failure/error)
    exit 2
fi

# If the age is greater than or equal to 18, the user is eligible to vote
if [ "$age" -ge 18 ]; then
    echo "You are eligible to vote."
# The age is less than 18
else
    echo "You are not eligible to vote yet."
fi
```
![Age eligibility error message](/tasks/images/03-deep-on-shell-scripting/03-user-inputs.png)

3- Create a script named usercheck.sh that takes a username as an argument and prints its login shell if the user exists, or an error if not.

```bash
#!/bin/bash

# Get the username from the first argument
username="$1"

# Check if the username exists in /etc/passwd
if grep -q "^$username:" /etc/passwd; then
    # Extract and print the login shell
    shell=$(grep "^$username:" /etc/passwd | cut -d: -f7)
    echo "Login shell for $username: $shell"
else
    echo "Error: User $username does not exist."
    exit 1
fi
```
![User check message](/tasks/images/03-deep-on-shell-scripting/04-user-inputs.png)

## Loops and File Management

1- Create a script named countdown.sh that asks for a number and uses a for loop to count down from it to 1, then prints "Go!".

```bash
#!/bin/bash

# Read the number from the user
read -p "Enter a number: " number

# Countdown from the number to 1
for (( i=number; i>=1; i-- )); do
    echo "$i"
done

echo "Go!"
```
![Countdown message](/tasks/images/03-deep-on-shell-scripting/01-loops.png)

2- Create a script named mybackup that copies every .txt file in the current directory and adds .bak to its name (notes.txt to notes.txt.bak).

```bash
#!/bin/bash

# Loop through all .txt files in the current directory
for file in *.txt; do
    # Copy each file to a new file with .bak appended
    cp "$file" "$file.bak"
done
```
![Backup message](/tasks/images/03-deep-on-shell-scripting/02-loops.png)

3- Update mybackup to save the copies in a directory named backup, create it if it does not exist, and print how many files were copied.

```bash
#!/bin/bash

# Create backup directory if it doesn't exist
mkdir -p backup

# Initialize counter
count=0

# Loop through all .txt files in the current directory
for file in *.txt; do
    # Copy each file to the backup directory with .bak appended
    cp "$file" "backup/$file.bak"
    ((count++))
done

echo "$count files were copied to the backup directory."
```
![Backup with directory message](/tasks/images/03-deep-on-shell-scripting/03-loops.png)

4- Create a script named words.sh that uses a while loop to keep asking for words until the user types quit, then prints how many words were entered.

```bash
#!/bin/bash

# Initialize counter
count=0

# Loop until the user types quit
while true; do
    read -p "Enter a word (or 'quit' to exit): " word
    if [ "$word" == "quit" ]; then
        break
    fi
    ((count++))
done

echo "You entered $count words."
```
![Words message](/tasks/images/03-deep-on-shell-scripting/04-loops.png)

## Functions and Arithmetic

1- Create a script named product.sh that asks for two numbers and passes them to a function named multiply that prints their product.

```bash
#!/bin/bash

# Function to multiply two numbers
multiply() {
    local a=$1
    local b=$2
    echo $((a * b))
}

# Read two numbers from the user
read -p "Enter the first number: " num1
read -p "Enter the second number: " num2

# Call the multiply function with the two numbers
multiply "$num1" "$num2"
```
![Product message](/tasks/images/03-deep-on-shell-scripting/01-functions.png)

2- Create a script with a function named area that takes a length and a width as arguments and prints the area of the rectangle.

```bash
#!/bin/bash

# Function to calculate the area of a rectangle
area() {
    local length=$1
    local width=$2
    echo $((length * width))
}

# Read length and width from the user
read -p "Enter the length: " length
read -p "Enter the width: " width

# Call the area function with the length and width
area "$length" "$width"
```
![Area message](/tasks/images/03-deep-on-shell-scripting/02-functions.png)

3- Create a script named convert.sh with the functions c_to_f and f_to_c, then use case to run the conversion the user chooses.

```bash
#!/bin/bash

# Function to convert Celsius to Fahrenheit
c_to_f() {
    local c=$1
    echo $(( (c * 9 / 5) + 32 ))
}

# Function to convert Fahrenheit to Celsius
f_to_c() {
    local f=$1
    echo $(( (f - 32) * 5 / 9 ))
}

read -p "Enter the temperature: " temp
read -p "Convert to (c/f): " choice

case "$choice" in
    c) f_to_c "$temp" ;;
    f) c_to_f "$temp" ;;
    *) echo "Invalid choice" ;;
esac
```
![Convert message](/tasks/images/03-deep-on-shell-scripting/03-functions.png)

4- Write a function named is_even that returns 0 if a number is even and 1 if it is odd, then use it in an if statement.

```bash
#!/bin/bash

# Function to check if a number is even
is_even() {
    local num=$1
    if (( num % 2 == 0 )); then
        return 0
    else
        return 1
    fi
}

read -p "Enter a number: " number

if is_even "$number"; then
    echo "$number is even."
else
    echo "$number is odd."
fi
```
![Even message](/tasks/images/03-deep-on-shell-scripting/04-functions.png)

5- Update convert.sh to accept negative temperatures but reject non-numeric input, show the result with 1 decimal place, and repeat until the user types exit.

```bash
#!/bin/bash

c_to_f() {
    local c=$1
    printf "%.1f\n" "$(echo "scale=1; ($c * 9 / 5) + 32" | bc)"
}

f_to_c() {
    local f=$1
    printf "%.1f\n" "$(echo "scale=1; ($f - 32) * 5 / 9" | bc)"
}

while true; do
    read -p "Enter the temperature (or type exit to quit): " temp
    [[ "$temp" == "exit" ]] && break
    if ! [[ "$temp" =~ ^-?[0-9]+(\.[0-9]+)?$ ]]; then
        echo "Invalid input. Please enter a numeric value."
        continue
    fi
    read -p "Convert to (c/f): " choice
    case "$choice" in
        c) f_to_c "$temp" ;;
        f) c_to_f "$temp" ;;
        *) echo "Invalid choice" ;;
    esac
done
```
![Convert with validation message](/tasks/images/03-deep-on-shell-scripting/05-functions.png)

## Machine Setup Script

The script tools_setup.sh must prepare a new Ubuntu machine and report its state. The requirements are:
1- Take the package names as arguments (for example curl tree), install only the missing ones, check that each installation succeeded, and print the version of each tool.

2- Add a function named sysinfo that shows the username, hostname, free space on / and uptime, and saves them to sysinfo_<date>.log. Print a warning if / is more than 80% full.

```bash
#!/bin/bash

if [[ $# -eq 0 ]]; then
    echo "Usage: $0 <package1> [package2 ...]"
    exit 1
fi

is_installed() {
    dpkg -s "$1" &> /dev/null
}

print_version() {
    local tool=$1
    local version
    version=$("$tool" --version 2>/dev/null | head -n 1)
    [[ -z "$version" ]] && version=$(dpkg-query -W -f='${Version}' "$tool" 2>/dev/null)
    echo "$tool version: ${version:-unknown}"
}

install_packages() {
    local updated=false
    for pkg in "$@"; do
        if is_installed "$pkg"; then
            echo "$pkg is already installed."
        else
            if [[ "$updated" == false ]]; then
                sudo apt-get update -qq
                updated=true
            fi
            echo "Installing $pkg..."
            if sudo apt-get install -y -qq "$pkg" &> /dev/null && is_installed "$pkg"; then
                echo "$pkg installed successfully."
            else
                echo "Failed to install $pkg." >&2
                continue
            fi
        fi
        print_version "$pkg"
    done
}

sysinfo() {
    local log_file="sysinfo_$(date +%Y-%m-%d).log"
    local usage
    usage=$(df / --output=pcent | tail -n 1 | tr -d ' %')

    {
        echo "Username: $(whoami)"
        echo "Hostname: $(hostname)"
        echo "Free space on /: $(df -h / --output=avail | tail -n 1 | tr -d ' ')"
        echo "Uptime: $(uptime -p)"
    } | tee "$log_file"

    if (( usage > 80 )); then
        echo "WARNING: / is ${usage}% full!" | tee -a "$log_file"
    fi
}

install_packages "$@"
sysinfo
```
![Machine setup script output](/tasks/images/03-deep-on-shell-scripting/01-machine-setup.png)

