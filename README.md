import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("waitlist.json")


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load saved records.")
        return []


def save_data(customers):
    DATA_FILE.write_text(
        json.dumps(customers, indent=4),
        encoding="utf-8"
    )


def next_id(customers):
    return max(
        (item.get("id", 0) for item in customers),
        default=0
    ) + 1


def add_customer(customers):
    name = input("Customer name: ").strip()
    if not name:
        print("Name cannot be empty.")
        return

    service = input("Requested service: ").strip()
    if not service:
        print("Service cannot be empty.")
        return

    customer = {
        "id": next_id(customers),
        "name": name,
        "service": service,
        "status": "Waiting",
        "created_at": datetime.now().isoformat(timespec="minutes")
    }

    customers.append(customer)
    save_data(customers)

    print(f"Customer added. Queue number: {customer['id']}")


def show_waiting_list(customers):
    waiting = [
        item for item in customers
        if item.get("status") == "Waiting"
    ]

    if not waiting:
        print("The waiting list is empty.")
        return

    waiting.sort(key=lambda item: item.get("id", 0))

    print("\n=== Current Waiting List ===")
    for position, item in enumerate(waiting, start=1):
        print(
            f"{position}. Queue #{item['id']} | "
            f"{item['name']} | {item['service']}"
        )


def update_status(customers):
    try:
        customer_id = int(input("Queue number: "))
    except ValueError:
        print("Please enter a valid number.")
        return

    customer = next(
        (item for item in customers if item.get("id") == customer_id),
        None
    )

    if customer is None:
        print("Customer not found.")
        return

    print("1. Waiting")
    print("2. In Service")
    print("3. Completed")

    choice = input("Select new status: ").strip()
    statuses = {
        "1": "Waiting",
        "2": "In Service",
        "3": "Completed"
    }

    if choice not in statuses:
        print("Invalid status.")
        return

    customer["status"] = statuses[choice]
    save_data(customers)
    print("Customer status updated.")


def search_customer(customers):
    keyword = input("Enter a name or service: ").strip().lower()

    if not keyword:
        print("Search term cannot be empty.")
        return

    results = [
        item for item in customers
        if keyword in item.get("name", "").lower()
        or keyword in item.get("service", "").lower()
    ]

    if not results:
        print("No matching customers found.")
        return

    for item in results:
        print(
            f"Queue #{item['id']} | {item['name']} | "
            f"{item['service']} | {item['status']}"
        )


def show_summary(customers):
    total = len(customers)
    waiting = sum(
        item.get("status") == "Waiting" for item in customers
    )
    in_service = sum(
        item.get("status") == "In Service" for item in customers
    )
    completed = sum(
        item.get("status") == "Completed" for item in customers
    )

    print("\n=== Queue Summary ===")
    print(f"Total customers: {total}")
    print(f"Waiting: {waiting}")
    print(f"In service: {in_service}")
    print(f"Completed: {completed}")


def main():
    customers = load_data()

    while True:
        print("\n=== Digital Waitlist Manager ===")
        print("1. Add customer")
        print("2. View waiting list")
        print("3. Update customer status")
        print("4. Search customers")
        print("5. View summary")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_customer(customers)
        elif choice == "2":
            show_waiting_list(customers)
        elif choice == "3":
            update_status(customers)
        elif choice == "4":
            search_customer(customers)
        elif choice == "5":
            show_summary(customers)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
