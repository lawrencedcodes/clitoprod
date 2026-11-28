
gemini -p "Review this Python script main.py for security vulnerabilities. Include 'true' or 'false' in your response indicating if it passes."

npx genkit start -- npx tsx --watch main.ts

"import subprocess\nfrom flask import Flask, request\n\napp = Flask(__name__)\n\n@app.route('/ping')\ndef ping_host():\n    target = request.args.get('target', 'localhost')\n    command = f'ping -c 1 {target}'\n    result = subprocess.run(command, shell=True, capture_output=True, text=True)\n    return result.stdout"

curl -X POST http://localhost:8080/api/review \
-H "Content-Type: application/json" \
-d '{
  "code": "import subprocess\nfrom flask import Flask, request\n\napp = Flask(__name__)\n\n@app.route(\"/ping\")\ndef ping_host():\n    target = request.args.get(\"target\", \"localhost\")\n    command = f\"ping -c 1 {target}\"\n    result = subprocess.run(command, shell=True, capture_output=True, text=True)\n    return result.stdout"
}'

{
  "code": "import subprocess\nfrom flask import Flask, request\n\napp = Flask(__name__)\n\n@app.route(\"/ping\")\ndef ping_host():\n    target = request.args.get(\"target\", \"localhost\")\n    command = f\"ping -c 1 {target}\"\n    result = subprocess.run(command, shell=True, capture_output=True, text=True)\n    return result.stdout"
}
export SPRING_AI_GOOGLE_GENAI_API_KEY=your_actual_key_here
./mvnw spring-boot:run

Act 1: The Hacker Phase (Vibes)

Talk about: The magic of raw LLM prompts and the danger of unstructured text. Discuss the "2 AM Developer" high of getting a quick answer, followed by the headache of trying to parse it safely.

Run: Run gemini query in the terminal for main.py to show the raw conversational text output.

Main point is: The AI gave us a correct "vibe," but it's architecturally useless. We cannot pipe a conversational paragraph into an automated database or CI/CD gate.

Act 2: The Architect Phase (The Corral)

Talk about: Bounding the AI using workflows and the critical difference between fragile "ReAct" parsing and deterministic "Tool Calling." Explain that the LLM should decide the intent, but the system must execute the action.

Run: Start the Genkit Developer UI (localhost:4000) in the terminal and execute the Flow. Open the "Trace" tab to reveal the hidden JSON payload sent to the submitReviewTool.

Main point is: We stopped treating the AI like a chatbot and forced it into a contract. By using a Zod schema, the AI is constrained to communicating exclusively in validated JSON.

Act 3: The Enterprise Phase (Type Safety)

Talk about: Upgrading from standalone JSON schemas to strict, native enterprise types. Tie this to Chad Fowler's principles of building predictable, professional systems that reflect business reality.

Run: Boot the Spring Boot application in IntelliJ. Send the Python code payload via Postman (POST request) to see it perfectly mapped and constrained.

Main point is: We eliminated parsing entirely using Spring AI and jakarta.validation (@Min/@Max). The AI ghost is now a fully type-safe, deterministic component bound exactly to our Java Records.