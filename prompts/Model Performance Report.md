# 📊 Model Performance Optimization Report

> **Executive Summary:** Comparative analysis tracking metric shifts from Baseline to Optimized states across Training and Testing (RH) phases. Data compiled from `image.png`, `image_2.png`, and `image_3.png`.

---

## 1. absolute_optuna
*Source: `image.png`*

### **Training**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6766 ightarrow 0.7619$ | **+0.085** |
| **Table Rated Recall** | $0.1236 ightarrow 0.1317$ | **+0.008** |
| **Decline Precision** | $0.5859 ightarrow 0.6626$ | **+0.077** |

### **Testing (RH)**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6000 ightarrow 0.6962$ | **+0.096** |
| **Elite F1** | $0.7253 ightarrow 0.7285$ | **+0.003** |
| **Pref-NT Recall** | $0.4783 ightarrow 0.4957$ | **+0.017** |

> 🔄 **Decline Highlight:** Fully recovered from zero!
> * **F1:** $0.000 ightarrow 0.118$ | **Recall:** $0.000 ightarrow 0.067$ | **Precision:** $0.000 ightarrow 0.500$

---

## 2. squared_optuna
*Source: `image.png`*

### **Training**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6766 ightarrow 0.8770$ | **+0.200** |
| **Pref-NT Recall** | $0.5160 ightarrow 0.5245$ | **+0.009** |
| **Standard Recall** | $0.3271 ightarrow 0.3522$ | **+0.025** |
| **Table Rated Recall** | $0.1236 ightarrow 0.1803$ | **+0.057** |
| **Table Rated F1** | $0.1998 ightarrow 0.2031$ | **+0.003** |
| **Decline Precision** | $0.5859 ightarrow 0.8494$ | **+0.264** |

### **Testing (RH)**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6000 ightarrow 0.7500$ | **+0.150** |
| **Pref-NT Recall** | $0.4783 ightarrow 0.5130$ | **+0.035** |
| **Standard Recall** | $0.0606 ightarrow 0.1212$ | **+0.061** |
| **Standard F1** | $0.1081 ightarrow 0.1127$ | **+0.005** |
| **NS Precision** | $0.5524 ightarrow 0.5630$ | **+0.011** |

---

## 3. abs_mean_no_optuna
*Source: `image_2.png`*

### **Training**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6766 ightarrow 0.7655$ | **+0.089** |
| **NS Recall** | $0.7215 ightarrow 0.7532$ | **+0.032** |
| **Table Rated Recall** | $0.1236 ightarrow 0.1318$ | **+0.008** |

### **Testing (RH)**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **NS Recall** | $0.4907 ightarrow 0.5714$ | **+0.081** *(Strongest NS recall improvement on test of all models)* |

> 🔄 **Decline Highlight:** Fully recovered from zero!
> * **F1:** $0.000 ightarrow 0.118$ | **Recall:** $0.000 ightarrow 0.067$ | **Precision:** $0.000 ightarrow 0.500$

---

## 4. sq_median_no_optuna
*Source: `image_2.png`*

### **Training**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6766 ightarrow 0.8594$ | **+0.183** |
| **Standard Recall** | $0.3271 ightarrow 0.3781$ | **+0.051** |
| **Table Rated Recall** | $0.1236 ightarrow 0.1554$ | **+0.032** |
| **Decline Precision** | $0.5859 ightarrow 0.8552$ | **+0.269** |

### **Testing (RH)**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Pref-NT Recall** | $0.4783 ightarrow 0.5565$ | **+0.079** |
| **NS Recall** | $0.4907 ightarrow 0.5093$ | **+0.019** |
| **NS F1** | $0.5197 ightarrow 0.5273$ | **+0.008** |
| **Standard Recall** | $0.0606 ightarrow 0.1212$ | **+0.061** |
| **Standard F1** | $0.1081 ightarrow 0.1290$ | **+0.021** |

---

## 5. sq_mean_no_optuna
*Source: `image_3.png`*

### **Training**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **Elite Precision** | $0.6766 ightarrow 0.8482$ | **+0.172** |
| **Standard Recall** | $0.3271 ightarrow 0.3629$ | **+0.036** |
| **Table Rated Recall** | $0.1236 ightarrow 0.1741$ | **+0.051** |
| **Decline Precision** | $0.5859 ightarrow 0.8171$ | **+0.231** |

### **Testing (RH)**
| Metric Name | Baseline $ightarrow$ Optimized | Delta |
| :--- | :--- | :--- |
| **NS Recall** | $0.4907 ightarrow 0.5342$ | **+0.044** |
| **NS F1** | $0.5197 ightarrow 0.5260$ | **+0.006** |
| **Standard Recall** | $0.0606 ightarrow 0.0909$ | **+0.030** |
