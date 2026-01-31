# EasyPaint Plugin for Unreal Engine

**Plugin Name:** EasyPaint  
**Engine Compatibility:** Unreal Engine 5.4, 5.X  
**Author:** Piotr Macharzewski  

**Videos:**  
- [Teaser](https://youtu.be/v8zNuf8mFtc)  
- [Showcase](https://youtu.be/-MbVoUtTUQg)  
- [Tutorial](https://youtu.be/wmAfgRxLWvk)  

**Discord:** [Join](https://discord.gg/cTZBT8WMZX)  
**Fab Marketplace:** [View Listing](https://www.fab.com/listings/024a1b8e-d762-481c-86fe-736b9b654df6)

**Example Content Path:**  
`/EasyPaint/Content/Example/`

---

## Overview

The **EasyPaint** plugin is a modular framework for implementing painting mechanics in Unreal Engine. It enables customizable brush creation, precise paint stroke tracing, and dynamic paint behaviors on 3D meshes and surfaces. Designed for scalability, it supports network replication and late-joining clients, with built-in save/load functionality for persistent canvas states during gameplay.

### Key Features
- **Core Painting Mechanics** – Brush and canvas components for applying and rendering paint  
- **Modular Extensions** – Atom-based system for customizing brush appearance, tracing logic, and paint behavior  
- **Multiplayer Support** – Replication and late-join streaming of painted canvases  

---

## Plugin Architecture

EasyPaint uses a **component-driven architecture** built around two core components:

- `UEPBrushComponent` – produces paint input (where and how to paint)
- `UEPCanvasComponent` – receives paint input and renders it to a surface

These components are extended using **atoms**, which are small, modular logic units that can be combined to create different painting behaviors.

---

## Core Components

### Brush Component (`UEPBrushComponent`)
- **Purpose:** Represents a painting tool
- **Responsibilities:**
  - Evaluates brush style atoms
  - Performs trace atoms to find paint locations
  - Generates paint tasks
- **Typical Usage:** Attach to a pawn, weapon, tool, or any actor that should paint

### Canvas Component (`UEPCanvasComponent`)
- **Purpose:** Represents a paintable surface
- **Responsibilities:**
  - Executes paint tasks
  - Draws paint into a render target texture
  - Applies the result to a mesh material
- **Typical Usage:** Attach to an actor or mesh to make it paintable

---

## Modular Extensions (Atoms)

Atoms extend the behavior of the core components. Each atom type has a single, well-defined responsibility.

### Brush Style Atoms
- **Purpose:** Define how the brush looks
- **Controls:** Color, size, material, randomness
- **Base Class:** `UEPBrushStyleAtom`

**Built-in Variants:**
- `UEPBrushStyle_Default`
- `UEPBrushStyle_Random`
- `UEPBrushStyle_Eraser`

---

### Trace Atoms
- **Purpose:** Define where paint is applied
- **Controls:** Shape, direction, spread, hit detection
- **Base Class:** `UEPBrushTraceAtom`

**Built-in Variants:**
- `UEPBrushTrace_Spray`
- `UEPBrushTrace_Sphere`
- `UEPBrushTrace_Line`

---

### Paint Behavior Atoms
- **Purpose:** Define how paint behaves over time
- **Controls:** Animation, growth, dripping, procedural effects
- **Base Class:** `UEPPaintBehaviorAtom`

**Built-in Variants:**
- `UEPPaintBehavior_Default`
- `UEPPaintBehavior_Fill`
- `UEPPaintBehavior_Drip`
- `UEPPaintBehavior_Ripple`
- `UEPPaintBehavior_Swirl`
- `UEPPaintBehavior_Vine`

---

## Supporting Systems

### RPC Proxy Actor (`AEPProxyRPCActor`)
Handles network replication of brush actions and property changes.

### RPC Stream Proxy Actor (`AEPProxyRPCStreamActor`)
Streams canvas data to late-joining clients in multiplayer sessions.

### World Subsystem (`UEPWorldSubsystem`)
Tracks and manages EasyPaint components within a world.

### Game Subsystem (`UEPGameSubsystem`)
Persists canvas buffers across level transitions within a game instance.

---

## Usage Instructions

### Setup

#### 1. Add the Plugin
Place the plugin in your project:
```
YourProject/Plugins/EasyPaint
```

Enable it in your `.uproject` file:
```json
"Plugins": [
  {
    "Name": "EasyPaint",
    "Enabled": true
  }
]
```

---

#### 2. Configure Settings (Optional)
Open **Project Settings → Plugins → EasyPaint** and configure default materials such as:
- `DefaultBrushMaterial`
- `DefaultEraserMaterial`
- `DefaultRippleMaterial`

---

#### 3. Add a Brush Component
Attach `UEPBrushComponent` to an actor or component that should act as a painting tool.  
Call `SetPaintingActive(true)` to enable painting.

![Brush Setup](https://github.com/user-attachments/assets/d7cb1d7f-5d44-4d9f-949e-21f250487dd1)

---

#### 4. Add a Canvas Component
Add `UEPCanvasComponent` to:
- A mesh component in Blueprint, or
- An actor already placed in the level

![Canvas Setup](https://github.com/user-attachments/assets/df613959-ca09-4769-9d70-5e54c66ff950)

---

## Creating Custom Atoms

### Custom Brush Style Atom

**C++ Example**
```cpp
UCLASS()
class UEPBrushStyle_Custom : public UEPBrushStyleAtom
{
    GENERATED_BODY()

    virtual bool Evaluate_Implementation(
        float DeltaTime,
        const UEPBrushComponent* BrushComponent,
        FEPBrushStyle& OutBrushStyle) override
    {
        OutBrushStyle.Color = FLinearColor::Blue;
        OutBrushStyle.Size = 50.0f;
        OutBrushStyle.Material = GetMaterial();
        return true;
    }
};
```

**Blueprint Example:**  
![Custom Brush Style](https://github.com/user-attachments/assets/8e9f3ca2-47da-4398-ae29-a75eb32c9276)

---

### Custom Brush Trace Atom

**C++ Example**
```cpp
UCLASS()
class UEPBrushTrace_Simple : public UEPBrushTraceAtom
{
    GENERATED_BODY()

    virtual bool OnEvaluate_Implementation(
        float DeltaTime,
        const FTransform& BrushTransform,
        UEPBrushComponent* BrushComponent,
        TArray<FEPTraceAtomResult>& OutTraceResult) override
    {
        FVector Start = BrushTransform.GetLocation();
        FVector End = Start + BrushTransform.GetRotation().Vector() * TraceLength;

        return HandleLineTrace(
            BrushComponent->GetOwner(),
            Start,
            End,
            OutTraceResult);
    }

    float TraceLength = 200.0f;
};
```

**Blueprint Example:**  
![Custom Trace](https://github.com/user-attachments/assets/de31b25a-6921-4604-90b9-7c114784e727)

---

### Custom Paint Behavior Atom

**C++ Example**
```cpp
UCLASS()
class UEPPaintBehavior_Flash : public UEPPaintBehaviorAtom
{
    GENERATED_BODY()

protected:
    virtual bool OnEvaluateCoreParams_Implementation(
        float DeltaTime,
        UEPCanvasComponent* Canvas,
        int32 TaskID,
        FEPCanvasPaintTask& OutCanvasTask,
        bool& bHoldTask,
        float& OutSize,
        FVector2D& OutPosition,
        FLinearColor& OutColor) override
    {
        float& Progress = FlashProgress.FindOrAdd(TaskID, 0.0f);
        Progress = FMath::Min(Progress + DeltaTime / FlashDuration, 1.0f);

        float Alpha = (Progress <= 0.5f)
            ? Progress / 0.5f
            : (1.0f - Progress) / 0.5f;

        OutSize *= FMath::Lerp(1.0f, MaxSizeMultiplier, Alpha);
        bHoldTask = Progress < 1.0f;

        if (!bHoldTask)
        {
            FlashProgress.Remove(TaskID);
        }

        return true;
    }

private:
    UPROPERTY(EditAnywhere)
    float FlashDuration = 1.0f;

    UPROPERTY(EditAnywhere)
    float MaxSizeMultiplier = 2.0f;

    TMap<int32, float> FlashProgress;
};
```

**Blueprint Example (Grow & Fade):**  
![Custom Behavior](https://github.com/user-attachments/assets/814628ec-fe30-47d0-bd87-05d691fc2724)

---

## Debugging

- Enable `bShowDebugDraw` on trace atoms to visualize traces
- Override `DrawVisualization` for custom debug rendering
- Use the **Verify** button on `UEPBrushComponent` and `UEPCanvasComponent`

---

## Network Considerations

- Replication is handled via `AEPProxyRPCActor`
- Many brush methods expose a `bWithRPC` parameter (for example `ChangeMaterial`)
- `UEPCanvasComponent` enables late-join streaming by default via `bSupportLateJoinStreaming`

**Performance Notes:**
- If your project contains many canvases:
  - Consider disabling late-join streaming
  - Or reduce bandwidth usage by adjusting `MaxBytesPerRPC`

---

## Multiplayer Quick Setup

Painting in multiplayer requires the **brush transform to be consistent** between the server and all clients. EasyPaint supports two common workflows.

### Option A: Using `SetPaintingActive`

When using `SetPaintingActive`, the `UEPBrushComponent` transform must be synchronized manually.

You must ensure that the brush component:
- Is attached to a component with replicated transform  
**or**
- Has its transform replicated manually

#### Example (EasyPaint_Pawn_BP)

1. The locally controlled player sends a **Server RPC** with the desired brush position and rotation  
2. The server applies the transform  
3. The transform is propagated to other clients using:
   - a **NetMulticast RPC**, or
   - a replicated `Transform` variable  

---

### Option B: Using `Paint` With RPC

![FirstPersonCharacter Multiplayer Setup](https://github.com/user-attachments/assets/461e2148-930b-43ff-9b6c-a3e521939da1)

- Call `Paint` instead of `SetPaintingActive`
- Enable **With RPC**
- Call `Paint` only on the locally controlled player

In this mode, EasyPaint handles replication internally and no manual transform synchronization is required.

---

## Skeletal Mesh Painting

- Enable **Per-Poly Collision** on skeletal meshes
- This is required to correctly retrieve UV coordinates for painting
