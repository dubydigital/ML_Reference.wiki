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
![Alt Text](images/packageDependency.png)

```text
File → Add Package Dependencies
```

Enter:

```text
1. mlx-swift-lm: https://github.com/ml-explore/mlx-swift-lm
Add to Target: 
- MLXLLM
- MLXLMCommon
- MLXHuggingFace
```

```text
2. swift transformers: https://github.com/huggingface/swift-transformers
Add to Target: 
- Hub
- Tokenizers
- Transformers
```

```text
3. Huggingface: https://github.com/huggingface/swift-huggingface
Add to Target: 
- HuggingFace
```

Use:

```text
Versions:
mlx-swift-lm: 3.31.4
swift-huggingface: 0.9.0
swift-tranformers: 1.3.3 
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
//
//  LocalLLMService.swift
//  LLM Sliders
//
//  Created by Mark Dubouzet on 8/14/26.
//

import Foundation
import MLXLLM
import MLXLMCommon
import MLXHuggingFace
import HuggingFace
import Tokenizers

internal import Combine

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
            let model = try await #huggingFaceLoadModelContainer(
                configuration: LLMRegistry.gemma3_1B_qat_4bit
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

## Use a **physical iPhone**, not the iOS Simulator.

1. Launch the app while connected to the internet.
2. Tap **Load Model**.
3. Let the model download.
4. Tap **Generate Response**.
5. Read the locally generated response.

 