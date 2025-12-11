# User Creation Script

A Python script that generates a bash script for creating system users and groups based on a CSV file.

## Features

- Parses a CSV file containing user information
- Generates `groupadd` commands for new groups
- Generates `useradd` commands with group assignment and comments
- Sets initial passwords and enforces password expiration
- Handles duplicate usernames by appending numeric suffixes
- Skips existing system users and groups

## Requirements

- Python 3.x
- Linux system with `useradd`, `groupadd`, and `passwd` commands

## CSV File Format

The input CSV file must have the following header and format:

```
lastname,firstname,group,extension
Doe,John,Engineering,1234
Smith,Jane,Marketing,5678
```

## Usage

```bash
python3 make_create_user_script.py <csv_filename> > create_users.sh
```

Then execute the generated script:

```bash
chmod +x create_users.sh
sudo ./create_users.sh
```

## Generated Script Behavior

For each user in the CSV file, the script generates commands that:

1. Create the user with their group and a comment containing their full name and extension
2. Set an initial password based on the user's first name
3. Expire the password immediately (forcing a change on first login)
4. Set password expiration to 120 days

## Testing

Set the `TEST_MAKE_USERS` environment variable to use local `passwd` and `group` files instead of system files:

```bash
export TEST_MAKE_USERS=1
python3 make_create_user_script.py users.csv
```
