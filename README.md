import SwiftUI

@main
struct JARVISApp: App {
    @StateObject private var store = JARVISStore()

    var body: some Scene {
        WindowGroup {
            RootView()
                .environmentObject(store)
                .preferredColorScheme(.dark)
        }
    }
}
import Foundation

/// Stable boundary for future AI backends. Implement this protocol for Ollama,
/// an on-device model, or a cloud API without changing the HUD.
protocol AIProvider {
    var displayName: String { get }
    func send(_ prompt: String) async throws -> String
}

struct NoAIProvider: AIProvider {
    let displayName = "Keine KI verbunden"
    func send(_ prompt: String) async throws -> String {
        return "Die JARVIS-Oberfläche läuft lokal. Es ist noch kein KI-Modell verbunden. Später kannst du hier einen lokalen oder Cloud-Anbieter einsetzen."
    }
}
import SwiftUI

struct ChatView: View {
    @State private var prompt = ""
    @State private var messages: [String] = ["System: Offline-Modus. Noch kein KI-Modell verbunden."]
    private let provider: AIProvider = NoAIProvider()

    var body: some View {
        VStack(spacing: 12) {
            panel("KI-SCHNITTSTELLE", icon: "cpu") {
                Text("Provider: \(provider.displayName)").font(.system(size: 13)).foregroundStyle(.white)
                Text("Diese Schnittstelle ist vorbereitet. Ein echtes lokales Sprachmodell ist in diesem Build noch nicht enthalten.").font(.system(size: 11)).foregroundStyle(.white.opacity(0.55))
            }.padding(.horizontal, 20).padding(.top, 12)
            ScrollView {
                VStack(alignment: .leading, spacing: 10) {
                    ForEach(Array(messages.enumerated()), id: \.offset) { _, message in
                        Text(message).font(.system(size: 13)).foregroundStyle(.white.opacity(0.85)).frame(maxWidth: .infinity, alignment: .leading).padding(12).background(.white.opacity(0.05), in: RoundedRectangle(cornerRadius: 12))
                    }
                }.padding(.horizontal, 20)
            }
            HStack {
                TextField("Nachricht …", text: $prompt).textFieldStyle(.roundedBorder)
                Button("Senden") { send() }.font(.system(size: 13, weight: .bold)).foregroundStyle(.black).padding(.horizontal, 13).padding(.vertical, 11).background(.orange, in: Capsule())
            }.padding(.horizontal, 20).padding(.bottom, 10)
        }
    }
    private func send() {
        let value = prompt.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !value.isEmpty else { return }
        messages.append("Du: \(value)"); prompt = ""
        Task { let answer = (try? await provider.send(value)) ?? "Keine Antwort verfügbar."; await MainActor.run { messages.append("JARVIS: \(answer)") } }
    }
}

struct NotesView: View {
    @EnvironmentObject private var store: JARVISStore
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("LOKALE NOTIZEN").font(.system(size: 11, weight: .bold)).tracking(1.4).foregroundStyle(.orange)
            Text("Deine Notizen werden auf diesem iPad gespeichert.").font(.system(size: 12)).foregroundStyle(.white.opacity(0.5))
            TextEditor(text: $store.notes).scrollContentBackground(.hidden).padding(10).background(.white.opacity(0.05), in: RoundedRectangle(cornerRadius: 12)).foregroundStyle(.white)
        }.padding(20).padding(.top, 12)
    }
}
import SwiftUI

struct TasksView: View {
    @EnvironmentObject private var store: JARVISStore
    @State private var draft = ""

    var body: some View {
        VStack(spacing: 16) {
            HStack {
                TextField("Neue Aufgabe eingeben …", text: $draft).textFieldStyle(.roundedBorder)
                    .onSubmit(add)
                Button(action: add) { Image(systemName: "plus").font(.headline).foregroundStyle(.black).frame(width: 42, height: 42).background(.orange, in: RoundedRectangle(cornerRadius: 10)) }
            }
            .padding(.horizontal, 20).padding(.top, 12)
            ScrollView {
                VStack(spacing: 9) {
                    if store.tasks.isEmpty { Text("Noch keine Aufgaben angelegt.").foregroundStyle(.white.opacity(0.45)).padding(.top, 35) }
                    ForEach(store.tasks) { task in
                        Button { store.toggle(task) } label: {
                            HStack(spacing: 12) {
                                Image(systemName: task.isDone ? "checkmark.circle.fill" : "circle").foregroundStyle(task.isDone ? .green : .orange)
                                Text(task.title).strikethrough(task.isDone).foregroundStyle(task.isDone ? .white.opacity(0.35) : .white)
                                Spacer()
                            }.padding(14).background(.white.opacity(0.05), in: RoundedRectangle(cornerRadius: 12))
                        }.buttonStyle(.plain)
                    }
                }.padding(.horizontal, 20)
            }
            Spacer(minLength: 0)
        }
    }
    private func add() { store.addTask(draft); draft = "" }
}
