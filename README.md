def ajustar_entrenamiento(
    repeticiones_logradas,
    repeticiones_objetivo,
    tecnica_correcta,
    dolor
):
    if dolor:
        return "Detener ejercicio y evaluar"

    if tecnica_correcta and repeticiones_logradas >= repeticiones_objetivo:
        return "Considerar aumento pequeño de peso"

    return "Mantener peso y trabajar técnica"
