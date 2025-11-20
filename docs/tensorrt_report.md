
# Задание #6: TensorRT Throughput

### Результаты измерений:

| Провайдер | Throughput | Фактический провайдер |
|-----------|------------|---------------------|
| CUDA | 139.7 images/sec | CUDAExecutionProvider |
| TensorRT | 142.4 images/sec | CPUExecutionProvider |
| CPU | 141.3 images/sec | CPUExecutionProvider |

### Анализ:
- **TensorRT автоматически fallback на CPU** при ошибке инициализации
- **CUDA работает корректно** и показывает стабильную производительность
