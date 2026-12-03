from functools import wraps
import pandas as pd

FILE_PATH = "data.csv"
DELIMITER = ";"


# Декоратор для логирования действий
def action_logger(action_name):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print(f"\n[Выполняется: {action_name}]")
            result = func(*args, **kwargs)
            print("[Готово]")
            return result

        return wrapper

    return decorator


# Декоратор для автоматического сохранения таблицы в файл после изменений
def auto_save(func):
    @wraps(func)
    def wrapper(df, *args, **kwargs):
        updated_df = func(df, *args, **kwargs)
        updated_df.to_csv(FILE_PATH, sep=DELIMITER, index=False)
        print(f"Изменения сохранены в файл '{FILE_PATH}'.")
        return updated_df

    return wrapper


@action_logger("Просмотр таблицы")
def show_data(df):
    if df.empty:
        print("Таблица пуста.")
    else:
        print(df)


@action_logger("Добавление новой строки")
@auto_save
def add_row(df):
    new_row = {}
    print("Введите значения для каждого столбца:")
    for col in df.columns:
        val = input(f"  {col}: ")
        new_row[col] = val

    # Добавляем новую строку в конец DataFrame
    new_df = pd.DataFrame([new_row])
    return pd.concat([df, new_df], ignore_index=True)


@action_logger("Изменение ячейки")
@auto_save
def edit_cell(df):
    print(df)
    try:
        row_idx = int(input("Введите индекс строки для изменения: "))
        if row_idx not in df.index:
            print("Ошибка: такого индекса не существует.")
            return df

        col_name = input(
            f"Введите название столбца ({', '.join(df.columns)}): "
        )
        if col_name not in df.columns:
            print("Ошибка: такого столбца не существует.")
            return df

        new_val = input(
            f"Текущее значение: '{df.at[row_idx, col_name]}'. Введите новое: "
        )
        df.at[row_idx, col_name] = new_val
    except ValueError:
        print("Ошибка: индекс строки должен быть целым числом.")
    return df


@action_logger("Удаление данных")
@auto_save
def delete_data(df):
    print(df)
    mode = input("Что удалить? (1 - всю строку, 2 - очистить ячейку): ")

    try:
        row_idx = int(input("Введите индекс строки: "))
        if row_idx not in df.index:
            print("Ошибка: такого индекса не существует.")
            return df

        if mode == "1":
            df = df.drop(index=row_idx).reset_index(drop=True)
            print(f"Строка {row_idx} удалена.")
        elif mode == "2":
            col_name = input(
                f"Введите название столбца ({', '.join(df.columns)}): "
            )
            if col_name in df.columns:
                df.at[row_idx, col_name] = None  # Записываем пустое значение NaN
                print(
                    f"Ячейка [{row_idx}, '{col_name}'] очищена (заменена на NaN)."
                )
            else:
                print("Ошибка: столбец не найден.")
        else:
            print("Неверный выбор режима.")
    except ValueError:
        print("Ошибка: индекс должен быть числом.")

    return df


def main():
    # Загружаем файл (если файла нет, создаем тестовый на 10 строк для проверки)
    try:
        df = pd.read_csv(FILE_PATH, delimiter=DELIMITER)
    except FileNotFoundError:
        print(
            f"Файл '{FILE_PATH}' не найден. Создается новый тестовый датасет..."
        )
        df = pd.DataFrame({
            "Имя": [f"Студент_{i}" for i in range(1, 11)],
            "Возраст": [18 + (i % 4) for i in range(1, 11)],
            "Город": ["Москва", "Кемерово"] * 5,
        })
        df.to_csv(FILE_PATH, sep=DELIMITER, index=False)

    while True:
        print("\n=== МЕНЮ УПРАВЛЕНИЯ ДАТАСЕТОМ ===")
        print("1. Показать таблицу")
        print("2. Добавить строку")
        print("3. Изменить ячейку")
        print("4. Удалить строку или очистить ячейку")
        print("0. Выход")

        choice = input("Выберите действие: ")

        if choice == "1":
            show_data(df)
        elif choice == "2":
            df = add_row(df)
        elif choice == "3":
            df = edit_cell(df)
        elif choice == "4":
            df = delete_data(df)
        elif choice == "0":
            print("Выход из программы.")
            break
        else:
            print("Неизвестная команда, попробуйте снова.")


if __name__ == "__main__":
    main()

