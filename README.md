# Execel_Process
import pandas as pd

# -----------------------------
# Excel Data Processing Script
# -----------------------------
print("Excel Data Processing Script")

# Load Excel file
file_path = input("Enter the path of your Excel file: ")
sheet_name = input("Enter sheet name (or press Enter for first sheet): ") or 0

try:
    df = pd.read_excel(file_path, sheet_name=sheet_name)
except Exception as e:
    print(f"Error loading Excel file: {e}")
    exit()

print("\n--- Data Preview ---")
print(df.head())

# -----------------------------
# Filter Data
# -----------------------------
print("\n--- Filter Data ---")
print("Columns available:", df.columns.tolist())
filter_column = input("Enter column name to filter (or press Enter to skip): ")

if filter_column:
    filter_value = input(f"Enter value to filter {filter_column}: ")
    filtered_df = df[df[filter_column].astype(str).str.contains(filter_value)]
else:
    filtered_df = df

print("\nFiltered Data Preview:")
print(filtered_df.head())

# -----------------------------
# Sort Data
# -----------------------------
print("\n--- Sort Data ---")
sort_column = input("Enter column name to sort by (or press Enter to skip): ")

if sort_column:
    ascending = input("Sort ascending? (y/n, default y): ").lower() != "n"
    filtered_df = filtered_df.sort_values(by=sort_column, ascending=ascending)

print("\nSorted Data Preview:")
print(filtered_df.head())

# -----------------------------
# Extract Columns
# -----------------------------
print("\n--- Extract Columns ---")
columns_to_extract = input("Enter columns to extract (comma-separated, or Enter for all): ")
if columns_to_extract:
    cols = [col.strip() for col in columns_to_extract.split(",")]
    extracted_df = filtered_df[cols]
else:
    extracted_df = filtered_df

# Save to CSV
output_csv = input("Enter output CSV filename (default: output.csv): ") or "output.csv"
extracted_df.to_csv(output_csv, index=False)
print(f"Data saved to {output_csv}")

# -----------------------------
# Simple Calculations
# -----------------------------
print("\n--- Simple Calculations ---")
numeric_cols = extracted_df.select_dtypes(include=['int64', 'float64']).columns
if len(numeric_cols) > 0:
    for col in numeric_cols:
        total = extracted_df[col].sum()
        mean = extracted_df[col].mean()
        print(f"{col} -> Sum: {total}, Mean: {mean}")
else:
    print("No numeric columns available for calculations.")

print("\nProcessing Complete!")
