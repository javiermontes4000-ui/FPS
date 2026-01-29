

using UnityEngine;

public class PerformanceOptimizer : MonoBehaviour
{
    [Header("Configuración de FPS")]
    public int targetFPS = 60;   // FPS deseados
    public int minFPS = 30;      // FPS mínimo antes de bajar calidad

    [Header("Resolución")]
    public int resolutionStep = 50; // Pixels a reducir cuando baja FPS
    private int currentWidth;
    private int currentHeight;

    void Start()
    {
        // Ajustar FPS máximo
        Application.targetFrameRate = targetFPS;

        // Guardar resolución actual
        currentWidth = Screen.width;
        currentHeight = Screen.height;
    }

    void Update()
    {
        float currentFPS = 1.0f / Time.deltaTime;

        // Si los FPS bajan demasiado
        if (currentFPS < minFPS)
        {
            ReduceGraphics();
        }
        // Si los FPS están altos, subimos calidad poco a poco
        else if (currentFPS > targetFPS && QualitySettings.GetQualityLevel() < QualitySettings.names.Length - 1)
        {
            QualitySettings.IncreaseLevel();
        }
    }

    void ReduceGraphics()
    {
        // Reducir resolución
        currentWidth -= resolutionStep;
        currentHeight -= resolutionStep;

        // Limitar resolución mínima
        currentWidth = Mathf.Max(currentWidth, 640);
        currentHeight = Mathf.Max(currentHeight, 480);

        Screen.SetResolution(currentWidth, currentHeight, Screen.fullScreen);

        // Reducir calidad si es posible
        if (QualitySettings.GetQualityLevel() > 0)
        {
            QualitySettings.DecreaseLevel();
        }
    }
}
