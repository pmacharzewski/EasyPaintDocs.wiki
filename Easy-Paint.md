# EasyPaint Plugin for Unreal Engine

**Plugin Name:** EasyPaint  
**Engine Compatibility:** Unreal Engine 5.4, 5.5  
**Author:** Piotr Macharzewski  
**Videos:** [Teaser](https://youtu.be/v8zNuf8mFtc), [Showcase](https://youtu.be/-MbVoUtTUQg), [Tutorial](https://youtu.be/wmAfgRxLWvk)  
**Discord:**  [Link]( https://discord.gg/cTZBT8WMZX )   
**Fab:**  [Link]( https://www.fab.com/listings/024a1b8e-d762-481c-86fe-736b9b654df6 )

**Examples in Plugin's Content:** /EasyPaint/Content/Example/

---

## Overview
The **EasyPaint** plugin is a modular framework for implementing painting mechanics in Unreal Engine. It enables customizable brush creation, precise paint stroke tracing, and dynamic paint behaviors on 3D meshes and surfaces. Designed for scalability, it supports network replication and late-joining clients, with built-in save/load functionality for persistent canvas states during gameplay.

Key features include:
- **Core Painting Mechanics**: Brush and canvas components for applying and displaying paint.
- **Modular Extensions**: Flexible atoms for customizing brush appearance, tracing, and behavior.
- **Multiplayer**: Network replication and Late-Join support.

This documentation outlines the plugin’s architecture, core components, modular extensions, supporting elements, and usage instructions.

## Plugin Architecture

The EasyPaint plugin is structured around a **component-driven architecture**, with `UEPBrushComponent` and `UEPCanvasComponent` serving as the foundational elements. These core components are enhanced by modular extensions (atoms) and supported by additional systems for networking, world management, and persistence.

### Core Components


1. **Brush Component (`UEPBrushComponent`)**
   - **Purpose**: Manages the painting process, integrating brush styles, tracing, and behaviors.
   - **Role**: Acts as the primary interface for applying paint in the world, leveraging modular atoms.

2. **Canvas Component (`UEPCanvasComponent`)**
   - **Purpose**: Represents paintable object.
   - **Role**: Handles paint task execution and texture rendering, interacting with behaviors.

### Modular Extensions (Atoms)

The plugin uses an **atom-based system** to extend the functionality of the core components. These atoms act as modular extensions, providing customizable logic for painting:

1. **Brush Style Atoms**
   - **Purpose**: Define the visual properties of a brush (e.g., color, size, material).
   - **Base Class**: `UEPBrushStyleAtom`.
   - **Variants**: `UEPBrushStyle_Default`, `UEPBrushStyle_Random`, `UEPBrushStyle_Eraser`.

2. **Trace Atoms**
   - **Purpose**: Determine where paint is applied by tracing paths or shapes in the world.
   - **Base Class**: `UEPBrushTraceAtom`.
   - **Variants**: `UEPBrushTrace_Spray`, `UEPBrushTrace_Sphere`, `UEPBrushTrace_Line`.

3. **Paint Behavior Atoms**
   - **Purpose**: Apply dynamic effects to paint tasks (e.g., drips, ripples).
   - **Base Class**: `UEPPaintBehaviorAtom`.
   - **Variants**: `UEPPaintBehavior_Default`, `UEPPaintBehavior_Fill`, `UEPPaintBehavior_Drip`, `UEPPaintBehavior_Ripple`, `UEPPaintBehavior_Swirl`, `UEPPaintBehavior_Vine`.

### Supporting Elements

These elements provide infrastructure for networking, world management, and data persistence:

1. **RPC Proxy Actor (`AEPProxyRPCActor`)**
   - **Purpose**: Facilitates networked replication of brush actions and properties.

2. **RPC Stream Proxy Actor (`AEPProxyRPCStreamActor`)**
   - **Purpose**: Manages streaming of canvas data to late-join clients in multiplayer scenarios.

3. **World Subsystem (`UEPWorldSubsystem`)**
   - **Purpose**: Oversees EasyPaint components and canvas data within a world context.

4. **Game Subsystem (`UEPGameSubsystem`)**
   - **Purpose**: Persists canvas buffers across levels in a game instance.
---

## Class Descriptions

### Core Components

#### `UEPBrushComponent`
- **Purpose**: The central component for applying paint, integrating atoms for style and tracing.
- **Key Responsibilities**:
  - Coordinates with `UEPBrushStyleAtom` to define brush appearance.
  - Uses `UEPBrushTraceAtom` to detect paint application points.
  - Selects which Behavior to activate while painting.
- **Usage**: Attach to an actor and invoke `SetPaintingActive` to enable painting functionality.


#### `UEPCanvasComponent`
- **Purpose**: Handles received paint tasks and initializes a painting texture for attached parent mesh.
- **Key Responsibilities**:
  - Executes paint tasks received from `UEPBrushComponent`.
  - Interacts with `UEPPaintBehaviorAtom` to update task properties.
  - Maintains a render texture for displaying paint.
- **Usage**: Attach to a surface actor (Mesh Component) to receive and display paint.

### Modular Extensions (Atoms)

#### Brush Style Atoms (`EPBrushStyleAtom.h`)
- **`UEPBrushStyleAtom`** (Base):
  - Defines brush properties like color, size, and material.
  - Key Methods: `Evaluate`, `ChangeMaterial`, `ChangeColor`, `ChangeSize`.
- **`UEPBrushStyle_Default`**:
  - Simple brush with customizable properties.
  - Replicates initial values for multiplayer.
- **`UEPBrushStyle_Random`**:
  - Randomly selects from predefined styles with optional multipliers.
- **`UEPBrushStyle_Eraser`**:
  - Specialized for erasing paint with a Eraser material.

#### Trace Atoms (`EPBrushTraceAtom.h`)
- **`UEPBrushTraceAtom`** (Base):
  - Handles tracing logic to detect paint application points.
  - Key Methods: `Evaluate`, `HandleLineTrace`, `HandleSphereTrace`.
- **`UEPBrushTrace_Spray`**:
  - Simulates spray paint with multiple random traces.
- **`UEPBrushTrace_Sphere`**:
  - Uses a single sphere trace for precise application.
- **`UEPBrushTrace_Line`**:
  - Performs one or multiple line traces with configurable spread.

#### Paint Behavior Atoms (`EPPaintBehaviorAtom.h`)
- **`UEPPaintBehaviorAtom`** (Base):
  - Applies dynamic effects to paint tasks.
  - Key Methods: `EvaluateTask`, `RegisterTask`, `UpdateBehavior`.
- **`UEPPaintBehavior_Default`**:
  - Basic behavior with size and color multipliers.
- **`UEPPaintBehavior_Fill`**:
  - Expands paint to fill an area over time.
- **`UEPPaintBehavior_Drip`**:
  - Simulates dripping paint with splitting effects.
- **`UEPPaintBehavior_Ripple`**:
  - Creates an expanding ripple effect.
- **`UEPPaintBehavior_Swirl`**:
  - Generates a swirling paint motion.
- **`UEPPaintBehavior_Vine`**:
  - Produces a wandering, vine-like stroke.

### Supporting Elements

#### `AEPProxyRPCActor`
- **Purpose**: Handles networked replication of brush actions.
- **Key Features**: Uses RPCs to synchronize brush properties (e.g., `Proxy_ChangeMaterial`).

#### `AEPProxyRPCStreamActor` (`EPProxyRPCStreamActor.h`)
- **Purpose**: Streams canvas data to late-join clients.
- **Key Features**: coordinates distributing canvas data between clients.

#### `UEPWorldSubsystem` (`EPWorldSubsystem.h`)
- **Purpose**: Manages EasyPaint components and canvas data and persists canvas buffers within world scope.

#### `UEPGameSubsystem` (`EPGameSubsystem.h`)
- **Purpose**: Persists canvas buffers across levels.

---

## Usage Instructions

### Setup
1. **Add the Plugin**:
   - Place the plugin files in your project's `Plugins` directory (e.g., `YourProject/Plugins/EasyPaint`).
   - Enable the plugin in your `.uproject` file:
     ```json
     "Plugins": [
         {
             "Name": "EasyPaint",
             "Enabled": true
         }
     ]
     ```

2. **Configure Settings**:
   - Open `UEasyPaintSettings` in the `ProjectSettings > Plugins > EasyPaint` to set default materials (e.g., `DefaultBrushMaterial`, `DefaultEraserMaterial`, `DefaultRippleMaterial`).

3. **Add UEPBrushComponent**:
   - Attach a `UEPBrushComponent` to an actor and invoke `**SetPaintingActive**` to enable painting.
![Tutotrial_BrushSetup](https://github.com/user-attachments/assets/d7cb1d7f-5d44-4d9f-949e-21f250487dd1)


4. **Add UEPCanvasComponent**:
   - Attach a `UEPCanvasComponent` to actor's Mesh Component to receive paint.
![Tutorial_CanvasSetup](https://github.com/user-attachments/assets/df613959-ca09-4769-9d70-5e54c66ff950)


### Creating a Custom Brush Style Atom
   **Subclass a Brush Style Atom**:
   - In C++, inherit from `UEPBrushStyleAtom` and override `Evaluate_Implementation`.
   - Example:
     ```cpp
     UCLASS()
     class UEPBrushStyle_Custom : public UEPBrushStyleAtom {
         GENERATED_BODY()
         virtual bool Evaluate_Implementation(float DeltaTime, const UEPBrushComponent* BrushComponent, FEPBrushStyle& OutBrushStyle) override {
             OutBrushStyle.Color = FLinearColor::Blue;
             OutBrushStyle.Size = 50.0f;
             OutBrushStyle.Material = GetMaterial();
             return true;
         }
     };
     ```
   - Blueprint Example:
![Tutorial_CustomStyleBP](https://github.com/user-attachments/assets/8e9f3ca2-47da-4398-ae29-a75eb32c9276)

### Creating a Custom Brush Trace Atom
   **Subclass `UEPBrushTraceAtom`.
   - In C++, inherit from `UEPBrushTraceAtom` and override `OnEvaluate_Implementation`.
   - Example:
```cpp
UCLASS()
class UEPBrushTrace_Simple : public UEPBrushTraceAtom {
    GENERATED_BODY()

    virtual bool OnEvaluate_Implementation(float DeltaTime, const FTransform& BrushTransform, UEPBrushComponent* BrushComponent, TArray<FEPTraceAtomResult>& OutTraceResult) override {

        FVector Start = BrushTransform.GetLocation();
        FVector End = Start + BrushTransform.GetRotation().Vector() * TraceLength;

        // Use the built-in line trace helper
        return HandleLineTrace(BrushComponent->GetOwner(), Start, End, OutTraceResult);
    }

    float TraceLength = 200.0f;
};
```   
   - Blueprint Example:   
![Tutorial_CustomTraceBP](https://github.com/user-attachments/assets/de31b25a-6921-4604-90b9-7c114784e727)

### Creating a Custom Behavior Atom
   **Subclass `UEPPaintBehaviorAtom`.
   - In C++, inherit from `UEPPaintBehaviorAtom` and implement custom logic in `OnEvaluateCoreParams_Implementation`..
   - Example:
```cpp
UCLASS()
class UEPPaintBehavior_Flash : public UEPPaintBehaviorAtom {
    GENERATED_BODY()

public:
    UEPPaintBehavior_Flash() {}
protected:
    virtual bool OnEvaluateCoreParams_Implementation(float DeltaTime, UEPCanvasComponent* Canvas, int32 TaskID, FEPCanvasPaintTask& OutCanvasTask, bool& bHoldTask, float& OutSize, FVector2D& OutPosition, FLinearColor& OutColor) override {
        // Track progress for this task
        float& Progress = FlashProgress.FindOrAdd(TaskID, 0.0f);

        // Update progress
        Progress = FMath::Min(Progress + DeltaTime / FlashDuration, 1.0f);

        // Calculate size: grows to max, then shrinks back
        float Alpha = Progress <= 0.5f ? Progress / 0.5f : (1.0f - Progress) / 0.5f;
        OutSize *= FMath::Lerp(1.0f, MaxSizeMultiplier, Alpha);

        // Hold task until flash completes
        bHoldTask = Progress < 1.0f;

        // Clean up when done
        if (!bHoldTask) {
            FlashProgress.Remove(TaskID);
        }

        return true;
    }

private:
    UPROPERTY(EditAnywhere)
    float FlashDuration = 1.0f; // Duration of the flash effect
    UPROPERTY(EditAnywhere)
    float MaxSizeMultiplier = 2.0f; // Maximum size increase factor
    TMap<int32, float> FlashProgress; // Tracks progress per task
};
```   
   - Blueprint Example: Grow and Fade effect   
![Tutorial_CustomBehavior](https://github.com/user-attachments/assets/814628ec-fe30-47d0-bd87-05d691fc2724)

---

### Debugging
- Enable `bShowDebugDraw` on trace atoms to visualize traces in-game or in-editor.
- Use the `DrawVisualization` method to add custom debug rendering.
- Use `**Verify**` button on UEPCanvas and UEPBrush Components

---

## Network Considerations
- The plugin supports replication via `AEPProxyRPCActor`. Use the `bWithRPC` parameter in methods like `ChangeMaterial` to propagate changes across the network.
- UEPCanvasComponent has bSupportLateJoinStreaming property enabled by default. It enables streaming canvas data between clients so late joining players can see already painted canvas.
- If there are multiple canvases in game consider disabling bSupportLateJoinStreaming as it may add a lot of network bandwidth or adjust MaxBytesPerRPC property.
---

## Skeletal Mesh Painting
- Enable **Per Poly Collision** in order to paint on skeletal mesh. At the moment, this is needed to read UV position from skeletal mesh.

