# MLX Swift Integration


# Local LLM iOS POC with MLX Swift

## Step 1: Create the Xcode Project

In Xcode, create a new project:

```text
File → New → Project
iOS → App
```

Use:

```text
Interface: SwiftUI
Language: Swift
Deployment target: iOS 17.0 or later
```

Name it something like:

```text
HistoricalLLMPOC
```

---

## Step 2: Add the MLX Swift Package

In Xcode:

```text
File → Add Package Dependencies
```


![Alt Text](images/packageDependency.png)

Enter:

```text
https://github.com/ml-explore/mlx-swift-lm
```

Apple's standard process for adding a Swift package is **File → Add Package Dependency**, followed by the source repository URL.

### Which Package Version?

For a first production-oriented POC, pin the package rather than selecting the moving `main` branch.

Use:

```text
Exact Version: 2.31.3
```

The repository's `main` branch is now the newer 3.x API and contains breaking changes. The 2.x release uses a simpler API for loading models directly by Hugging Face ID.

When Xcode asks which package products to add, add:

```text
MLXLLM
MLXLMCommon
```

Add them to your main application target.

---

## Step 3: Build Once

Press:

```text
Command + B
```

This allows Xcode to resolve and compile the package before you write the rest of the application.

---

# Create the Model Service

Create a new Swift file:

```text
LocalLLMService.swift
```

Add:

```swift
import Foundation
import MLXLLM
import MLXLMCommon

@MainActor
final class LocalLLMService: ObservableObject {

    @Published var status = "Model not loaded"
    @Published var response = ""
    @Published var isGenerating = false

    private var session: ChatSession?

    func loadModel() async {
        guard session == nil else {
            status = "Model already loaded"
            return
        }

        status = "Downloading and loading model…"

        do {
            let model = try await loadModel(
                id: "mlx-community/Qwen3-0.6B-4bit"
            )

            session = ChatSession(model)
            status = "Model loaded"
        } catch {
            status = "Model loading failed: \(error.localizedDescription)"
        }
    }

    func sendPrompt(_ prompt: String) async {
        guard let session else {
            response = "Load the model first."
            return
        }

        guard !prompt.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else {
            response = "Enter a prompt."
            return
        }

        isGenerating = true
        response = ""

        do {
            response = try await session.respond(to: prompt)
        } catch {
            response = "Generation failed: \(error.localizedDescription)"
        }

        isGenerating = false
    }
}
```

The 2.x MLX Swift LM API uses this basic pattern:

```swift
let model = try await loadModel(id: "...")
let session = ChatSession(model)
let answer = try await session.respond(to: "...")
```

---

# Create the SwiftUI Screen

Replace your `ContentView.swift` with:

```swift
import SwiftUI

struct ContentView: View {

    @StateObject private var llm = LocalLLMService()

    @State private var prompt = """
    You are President Abraham Lincoln.

    The date is November 18, 1863.
    You are in Gettysburg, Pennsylvania.

    Remain in character.
    Do not use profanity.
    Do not mention events that occur after November 18, 1863.
    Keep your response under 100 words.

    Introduce yourself to a visitor.
    """

    var body: some View {
        NavigationStack {
            Form {
                Section("Model") {
                    Text(llm.status)

                    Button("Load Model") {
                        Task {
                            await llm.loadModel()
                        }
                    }
                    .disabled(llm.isGenerating)
                }

                Section("Prompt") {
                    TextEditor(text: $prompt)
                        .frame(minHeight: 220)

                    Button {
                        Task {
                            await llm.sendPrompt(prompt)
                        }
                    } label: {
                        if llm.isGenerating {
                            ProgressView()
                        } else {
                            Text("Generate Response")
                        }
                    }
                    .disabled(llm.isGenerating)
                }

                Section("Response") {
                    if llm.response.isEmpty {
                        Text("The model's response will appear here.")
                            .foregroundStyle(.secondary)
                    } else {
                        Text(llm.response)
                            .textSelection(.enabled)
                    }
                }
            }
            .navigationTitle("Local LLM POC")
        }
    }
}
```

---

# Run It

Use a **physical iPhone**, not the iOS Simulator.

1. Launch the app while connected to the internet.
2. Tap **Load Model**.
3. Let the model download.
4. Tap **Generate Response**.
5. Read the locally generated response.

The Qwen3 0.6B four-bit MLX conversion is approximately **335 MB**, uses an Apache 2.0 license, and is formatted specifically for MLX.

The first run requires internet access because the model is downloaded from Hugging Face.

Once the files are cached on the device, subsequent generations can run locally without sending prompts to an external LLM service.

---

# Why Start with Qwen3 0.6B?

For a POC, it is:

* Small enough to download quickly
* Less demanding than a 1.7B or 4B model
* Capable of basic instructions and roleplay
* Available in four-bit MLX format
* Easy to replace later

It will not necessarily be your final historical-character model.

A 0.6B model may occasionally:

* Ignore instructions
* Repeat itself
* Invent details
* Get historical facts wrong
* Break character

The goal right now is only to prove that local generation works.

Once the POC runs, test a larger model by changing one line:

```swift
let model = try await loadModel(
    id: "mlx-community/Qwen3-1.7B-4bit"
)
```

Keep the 0.6B version until the complete pipeline works.

---

# A Simpler Non-Character Prompt

Before testing Lincoln, confirm basic generation with:

```swift
await llm.sendPrompt(
    "Explain what an iPhone is in three short sentences."
)
```

Then test character instructions:

```swift
let prompt = """
You are Abraham Lincoln.

Current date: November 18, 1863.
Current location: Gettysburg, Pennsylvania.

A visitor asks:
Mr. President, why have you come to Gettysburg?

Answer in character using fewer than 80 words.
Do not mention events after the current date.
"""
```

---

# What You Are Not Bundling Yet

At this stage, the model is:

```text
Downloaded from Hugging Face on first use
        ↓
Stored in the app's local container/cache
        ↓
Executed locally through MLX
```

It is not yet embedded directly inside the `.ipa`.

That is preferable for the POC because it avoids adding hundreds of megabytes to every development build.

Later, you can decide whether to:

* Bundle the model with the app
* Download it during onboarding
* Make it an optional downloadable asset
* Offer small and large model choices

---

# Your First Milestone

Stop after you can do these four things:

```text
1. Launch on a physical iPhone
2. Load Qwen3 0.6B
3. Submit a text prompt
4. Display the generated response
```

Once those four things work, the next step is to convert `LocalLLMService` into a persistent chat session with separate:

```text
System Prompt
     ↓
User Message
     ↓
LLM
     ↓
Assistant Message
     ↓
Conversation History
```

That will become the foundation for your historical-character conversation system.
