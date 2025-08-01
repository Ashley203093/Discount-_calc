def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        return price - (price * discount_percent / 100)
    else:
        return price

def main():
    try:
        price = float(input("Enter the original price of the item: "))
        discount_percent = float(input("Enter the discount percentage: "))

        final_price = calculate_discount(price, discount_percent)

        if discount_percent >= 20:
            print(f"The final price after a {discount_percent}% discount is: {final_price:.2f}")
        else:
            print(f"No discount applied. The price remains: {final_price:.2f}")
    except ValueError:
        print("Invalid input. Please enter numeric values for price and discount.")

if __name__ == "__main__":
    main()
