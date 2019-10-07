You can add new fuel types that _any_ craft can use by adding and/or modifying this example in the bottom of the `config.yml` from Movecraft.
```
FuelTypes:
    17: 5.0
```
The first number, `17`, is the Numerical Item ID for the Log variants of: Oak, Spruce, Birch, and Jungle.

The second number, `5.0`, is the maximum distance travelled (in blocks) on one item of fuel, based on the particular craft's fuel burn-rate, eg: `2.5`.

Here is (hopefully) an accurate equation in which fuel-capacity is calculated (based on the previously given data: `5.0`, `2.5`, `fuel-item-amount`).

```
5.0 - (2.5 + x)

# Where 'x' is the amount of fuel items. 

```