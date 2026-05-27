"""
Programa para gestionar precios de menú de restaurante con promoción.
Problema 2 - Fase 5 Evaluación Final POA
Estudiante: Juan Camilo Alzate Diaz
Grupo: 213022_214
Tutor: Usein Gonzalez Zapata
"""

def calcular_precio_final(precio_base, categoria, categoria_objetivo="Postres", umbral=15000):
    """
    Calcula el precio final aplicando 15% de descuento si se cumplen las condiciones.
    """
    if categoria.lower() == categoria_objetivo.lower() and precio_base > umbral:
        descuento = precio_base * 0.15
        return precio_base - descuento
    else:
        return precio_base

def main():
    # Matriz con 10 productos (más de los 6 requeridos) de diferentes categorías
    menu = [
        ["Hamburguesa Clásica", "Platos Principales", 25000],
        ["Pizza Margherita", "Platos Principales", 32000],
        ["Ensalada César", "Entradas", 12000],
        ["Sopa de Tomate", "Entradas", 8000],
        ["Tiramisú", "Postres", 18000],
        ["Cheesecake", "Postres", 22000],
        ["Brownie con Helado", "Postres", 16000],
        ["Coca Cola", "Bebidas", 5000],
        ["Jugo Natural", "Bebidas", 7000],
        ["Agua Mineral", "Bebidas", 4000]
    ]
    
    print("=== MENÚ DEL RESTAURANTE CON PROMOCIÓN ===")
    print("Categoría objetivo: Postres | Umbral para descuento: $15,000")
    print("-" * 70)
    print(f"{'Producto':<30} {'Categoría':<20} {'Precio Base':<15} {'Precio Final':<15}")
    print("-" * 70)
    
    for producto in menu:
        nombre, categoria, precio_base = producto
        precio_final = calcular_precio_final(precio_base, categoria)
        print(f"{nombre:<30} {categoria:<20} ${precio_base:>10,.0f}   ${precio_final:>10,.0f}")
    
    print("-" * 70)
    print("¡Promoción aplicada exitosamente a postres mayores a $15,000!")

if __name__ == "__main__":
    main()
