# Chip layout

![](https://github.com/utah-MFDA/component_library/blob/master/wiki_pictures/smart_toilet_diagram.png)

# Global Values

## Pressure
P_A = P_B = P_C = 34.45 kPa

P_out = 0 Pa

## Concentration
C_A = 1.00 ppm

C_B = 0.00 ppm

## Viscosity
nu  = 0.001 Pa*s (water at 20 deg C)

# Component Values

## Serpentine Channel A
**Resistence (R_A):** 30296.58710400001

**Footpint width:** 0.001064 m, **Bends:** 5

## Straight Channel B
**Resistence (R_B):** 25/225*R_A = 3369.4512600000007

**Length:** 0.00071 m

## Serpentine Channel C
**Resistence (R_C):** 4201126.745088

**Footpint width:** 0.01362 m, **Bends:** 64

## Serpentine Channel D
**Resistence (R_D):** 30296.59

**Footpint width:** 0.001064 m, **Bends:** 5

## Mixer D
**Resistance (one length, R_ch):** 474.5706000000002

**Length:** 0.0001 m

## Mixer E
**Resistance (one length, R_ch):** 473.81

**Length:** 0.0001 m

# Test Plan

## Zone 1 (isolated)
**Nodes:** A (in), D1 (out)

**Component(s):** Serpentine Channel

### Analytical Results

|         | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|---------|-------------------|---------------------|-------------------------|
| Node A  | 34450.00          | 1.14                | 1.00                    |
| Node D1 | 0.00              | 1.14                | 1.00                    |

### Simulated Results
|         | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|---------|-------------------|---------------------|-------------------------|
| Node A  | 34000             | -1.14               | ?                       |
| Node D1 | 0.00              | -1.14               | ?                       |

## Zone 1 (duplicated)
**Nodes:** A (in), B (middle), D1 (out)

**Component(s):** 2 Serpentine Channels

### Analytical Results

|         | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|---------|-------------------|---------------------|-------------------------|
| Node A  | 34450.00          | 0.57                | 1.00                    |
| Node B  | 17180.94          | 0.57                | 1.00                    | 
| Node D1 | 0.00              | 0.57                | 1.00                    |

### Simulated Results
|         | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|---------|-------------------|---------------------|-------------------------|
| Node A  | 34450             | -0.569              | ?                       |
| Node B  | 17200             | -0.569              | ?                       | 
| Node D1 | 0                 | -0.569              | ?                       |

|           | **Analytical** | **Simulated** | **Percent Error** |
|-----------|----------------|---------------|-------------------|
| Q (m^3/s) | 0.5685         | 0.569         | 0.088%            |
| Pb        | 17225          | 17200         | 0.1451%           |

## Zone 2 (isolated)
**Nodes:** B (in), D2 (out)

**Component(s):** Straight Channel

### Analytical Results

|         | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|---------|-------------------|---------------------|-------------------------|
| Node B  | 34450.00          | 10.23               | 0.00                    |
| Node D2 | 0.00              | 10.23               | 0.00                    |

### Simulated Results
|         | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|---------|-------------------|---------------------|-------------------------|
| Node B  | 34400             | -10.2               | ?                       |
| Node D2 | 0                 | -10.2               | ?                       |

## Mixer Flow test (isolated)
**Nodes:** D1 (in), D2 (in), Dout (out)

**Component(s):** T-Junction

|           | **Analytical** | **Simulated** | **Percent Error** |
|-----------|----------------|---------------|-------------------|
| Q1 (m^3/s)| 24             | 27.3          | 1.2%              |
| Q2        | 24             | 27.3          | 1.2%              |
| Qout      | 48             | 54.5          | 1.4%              |
| Pi (Pa)   | 22967          | 22966.7       | 0.1%              |

# Zones 1 and 2 Flow test

**Nodes:** A (in), B (in), D1, D2, Dout (out)

**Component(s):** Serpentine A, Straight B, T-Junction D

|           | **Analytical** | **Simulated** | **Percent Error** |
|-----------|----------------|---------------|-------------------|
| Q1 (m^3/s)| 1              | 26.1          | 2510%             |
| Q2        | 7.9            | 27.7          | 250.6%            |
| Qout      | 8.9            | 53.8          | 504.5%            |
| Pi (Pa)   | 4201           | 22700         | 440.3%            |

## Full Chip Flow test
Success condition: sum(flow rates in) = sum(flow rates out) (satisfies conservation of mass)

Flow rates in:

Q(A) = 10.1 m^3/s

Q(B) = 10.8 m^3/s

Q(C) = 4.93 m^3/s

Q(A) + Q(B) + Q(C) = 25.83 m^3/s

Flow rate out:

Q(F) = 25.8 m^3/s
