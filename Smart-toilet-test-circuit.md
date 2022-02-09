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
**Resistence (R_A):** 30296.59

**Footpint width:** 0.001064 m, **Bends:** 5

## Straight Channel B
**Resistence (R_B):** 25/225*R_A = 3366.29

**Length:** 0.00071 m

## Serpentine Channel C
**Resistence (R_C):** 4201126.745088

**Footpint width:** 0.01362 m, **Bends:** 64

## Serpentine Channel D
**Resistence (R_D):** 30296.59

**Footpint width:** 0.001064 m, **Bends:** 5

## Mixer D
**Resistance (one length, R_ch):** 473.81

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

## Mixer (isolated)
**Nodes:** D1 (in), D2 (in), Dout (out)

**Component(s):** T-Junction

### Analytical Results

|           | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|-----------|-------------------|---------------------|-------------------------|
| Node D1   | 34450.00          |                     | 1.00                    |
| Node D2   | 34450.00          |                     | 0.00                    |
| Node Dout | 0.00              |                     | 0.50                    |

### Simulated Results
|           | **Pressure (Pa)** | **Flow Rate (L/s)** | **Concentration (ppm)** |
|-----------|-------------------|---------------------|-------------------------|
| Node D1   |                   |                     |                         |
| Node D2   |                   |                     |                         |
| Node Dout |                   |                     |                         |


## Zones 1 and 2 (connected)
**Nodes:** A (in), B (in), Dout (out)

**Component(s):** Serpentine, Straight Channel, T-junction

### Expected results

1. Flow rate in = Flow rate out

Q_A + Q_B = Q_Dout

2. delP = QR (for each nodeset)

P_A - P_D1 = Q_A * 30296.59

P_B - P_D2 = Q_B * 3840.1
