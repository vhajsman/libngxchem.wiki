In libngxchem library, every physical quantity is represented as a **separate data type** or structure, containing
* **value** in SI unit,
* **units** for conversions,
* **methods** for calculations and unit conversions.

| Quantity            | Symbol | SI Unit                | Data type                |
|---------------------|--------|------------------------|--------------------------|
| Temperature         | T      | Kelvin (K)             | `ngxchem::Temp`          |
| Energy              | E      | Joule (J)              | `ngxchem::Energy`        |
| Mass                | M      | Kilogram (Kg)          | `ngxchem::Mass`          |
| Molar concentration |        | Mols per liter (mol/L) | `ngxchem::Concentration` |

# Temperature (T)
```cpp
struct ngxchem::Temp {
    double K; // temperature in kelvin
    constexpr Temp();
    constexpr Temp(double kelvin);
    Temp& operator=(const Temp& other);
    Temp& operator=(double kelvin);
    constexpr Temp operator+(const Temp& other) const;
    constexpr Temp operator-(const Temp& other) const;
    constexpr Temp& operator+=(const Temp& other);
    constexpr Temp& operator-=(const Temp& other);
    constexpr double toCelsius() const;
    constexpr static Temp fromValue(double celsius);
    constexpr double toEnergyParticle() const;   // [J] per particle
    constexpr double toEnergyMol() const;        // [J/mol]
};
```