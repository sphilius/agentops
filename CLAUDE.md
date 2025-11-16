# CLAUDE.md - AgentOps Repository Guide

**Last Updated:** 2025-11-16
**Current Version:** 0.3.25
**Current Branch:** `claude/add-project-documentation-011k6thaEFiwbv6d7rH1nwpj`
**Repository Status:** Active Development, Stable Release

---

## Quick Overview

**AgentOps** is an observability and DevTool platform for AI agents built with Python. It provides session replays, monitoring, debugging, analytics, and security features for AI agents across multiple frameworks and LLM providers.

**Key Mission:** Enable developers to build, evaluate, and monitor AI agents from prototype to production with comprehensive visibility into execution, costs, and security.

**Primary Users:** AI developers using frameworks like CrewAI, AG2 (AutoGen), LangChain, and LlamaIndex.

---

## Repository Structure

```
agentops/                           # Main Python package (35 core files)
├── llms/                          # LLM provider instrumentation
│   ├── providers/                 # 13+ LLM provider integrations
│   └── tracker.py                 # Core instrumentation logic
├── partners/                      # Framework integrations (LangChain, AutoGen, TaskWeaver)
├── client.py                      # Main singleton client class
├── session.py                     # Session management and event queue
├── event.py                       # Event data structures
├── decorators.py                  # @record_action, @track_agent, @record_tool
├── config.py                      # Configuration management
├── http_client.py                 # Backend communication
├── helpers.py, host_env.py, etc.  # Utilities
└── __init__.py                    # Public API exports

tests/                             # 15+ test files
├── unit/                          # Unit tests (Python 3.9-3.13)
├── integration/                   # Integration tests (Python 3.12-3.13)
├── langchain_handlers/            # Framework-specific tests
└── fixtures/                      # Test data and mocking

examples/                          # 20+ integration examples
├── openai_examples/
├── anthropic_examples/
├── crewai_examples/
├── autogen_examples/
└── [15+ more]

docs/                              # 122 MB of documentation
├── v1/                            # Latest docs (mint.json)
└── v0/                            # Legacy docs

.github/workflows/                 # CI/CD (testing, publishing, static analysis)
```

---

## Core Technology Stack

| Component | Details |
|-----------|---------|
| **Language** | Python 3.9 - 3.13 |
| **Package Manager** | UV (modern, fast replacement for pip/poetry) |
| **Build System** | Hatchling |
| **Core Dependencies** | requests, psutil, termcolor, PyYAML, packaging, OpenTelemetry |
| **Testing** | pytest, pytest-asyncio, pytest-mock, pyfakefs, pytest-recording, vcrpy |
| **Linting** | Ruff (linter + formatter) |
| **Type Checking** | mypy |
| **CI/CD** | GitHub Actions (Linux/Mac/Windows) |

---

## Supported Integrations

### LLM Providers (13+)
- OpenAI (GPT models)
- Anthropic (Claude)
- Google Gemini
- Cohere
- Mistral
- Groq
- AI21
- Ollama (local models)
- LiteLLM (100+ models via proxy)
- Llama Stack Client
- TaskWeaver
- And more...

### Frameworks
- CrewAI
- AG2 (formerly AutoGen)
- LangChain
- LlamaIndex
- Camel AI
- Llama Stack
- TaskWeaver
- SwarmZero

**Feature Support:** Full monitoring, instrumentation, cost tracking, token counting, error detection, tool usage analytics, multi-agent interaction tracking.

---

## Public API Surface

### Core Functions (from `__init__.py`)

**Session Management:**
```python
agentops.init(api_key)              # Initialize client with API key
agentops.start_session()            # Start recording
agentops.end_session(status)        # End session (Success/Failure/Timeout)
agentops.end_all_sessions()         # For testing
```

**Configuration:**
```python
agentops.configure(settings_dict)   # Apply settings
agentops.set_api_key(key)
agentops.set_parent_key(org_key)    # For org visibility
agentops.get_api_key()
agentops.get_session()              # Get active session
```

**Recording & Tagging:**
```python
agentops.record(data)               # Custom event recording
agentops.add_tags(tags)             # Add to existing tags
agentops.set_tags(tags)             # Replace all tags
```

**Decorators:**
```python
@agentops.record_action()           # Record action execution
@agentops.track_agent()             # Track agent methods
@agentops.record_tool()             # Record tool usage
```

**Instrumentation Control:**
```python
agentops.stop_instrumenting()       # Stop LLM patching
```

---

## Recent Development Activity (Last 30 commits)

### Major Recent Changes (v0.3.24 → v0.3.25)

1. **Improved LangChain Callback Handler** (b391685)
   - Enhanced integration with LangChain
   - Better event tracking and error handling

2. **Added Gemini API Integration** (543b180)
   - Google Gemini LLM provider support
   - Full instrumentation and cost tracking

3. **Infrastructure Modernization** (81c60c6, 828aa21)
   - Migrated to Hatchling packaging
   - Implemented UV-based workflow
   - Updated release processes

4. **Event System Refactoring** (65d532b)
   - ErrorEvent now inherits from base Event class
   - Cleaner inheritance hierarchy

5. **Provider Architecture Cleanup** (fa49968)
   - Renamed InstrumentedProvider → BaseProvider
   - Better code clarity

6. **Test Suite Overhaul** (ae0f11b)
   - Comprehensive test suite v0.4
   - Better async test support
   - Improved integration test coverage

7. **Dependency Management** (bfd6fd3, 180e853)
   - Fixed OpenTelemetry version conflicts
   - Added packaging dependency
   - Python 3.13 compatibility improvements

### Commit Pattern Analysis

**Categories of Work (Last 30 commits):**
- Features: ~35% (new providers, improvements, integrations)
- Bug Fixes: ~25% (linting, dependencies, specific issues)
- Infrastructure: ~20% (tooling, CI/CD, packaging)
- Refactoring: ~15% (code organization, architecture improvements)
- Documentation: ~5% (docs updates, examples)

---

## What's Worked Well

### ✅ Architecture & Design
- **Singleton pattern for Client:** Clean, thread-safe, easy to use
- **Provider abstraction layer:** Easy to add new LLM providers
- **Framework callback/hook pattern:** Non-intrusive integration with frameworks
- **Event-based system:** Extensible, clean separation of concerns
- **Multi-session support:** Can run multiple concurrent sessions

### ✅ Community & Adoption
- **15+ major projects** using AgentOps (MetaGPT, LlamaIndex, CrewAI, etc.)
- **Active GitHub community** with regular contributions
- **Clear API surface:** Developers learn it quickly (2-line quick start works)
- **Comprehensive documentation:** 122 MB with examples, tutorials, integration guides

### ✅ Testing & Quality
- **Comprehensive test coverage** across Python 3.9-3.13
- **Pre-commit hooks** ensure code quality automatically
- **Both unit and integration tests** for different scenarios
- **VCR-based recording** for reliable integration tests without external APIs

### ✅ Infrastructure & DevOps
- **Modern tooling:** UV package manager (faster than poetry), Hatchling build system
- **Multi-platform CI/CD:** Tests on Linux, macOS, Windows
- **Automated publishing:** GitHub Actions handles PyPI releases with OIDC tokens
- **Dependency management:** Well-organized, compatible across Python 3.9-3.13

### ✅ Framework Support
- **Native integrations:** LangChain, AutoGen, CrewAI, etc.
- **Provider breadth:** 13+ LLM providers covered
- **Progressive enhancement:** Works with minimal setup, allows deeper customization

---

## Challenges & Known Issues

### ⚠️ Dependency Complexity
- **OpenTelemetry versioning:** Different versions required for Python 3.9 vs 3.10+
- **Complex version constraints:** Some providers have tight version requirements
- **Python version fragmentation:** Integration tests only on 3.12-3.13, unit tests on all versions

**Impact:** Dependency resolution can be slow, dependency conflicts possible across ecosystem updates

### ⚠️ Testing Infrastructure
- **Integration tests limited to Python 3.12-3.13:** Some frameworks (like crewai-tools) don't support older Python
- **VCR recording maintenance:** Cassettes need manual updates when provider APIs change
- **Long integration test runtime:** 15-minute timeout required for full test suite

**Impact:** Reduced test coverage on Python 3.9-3.10, slower CI/CD cycles

### ⚠️ Documentation & Examples
- **122 MB of docs:** Hard to keep all examples synchronized with code
- **Provider-specific docs:** Each new provider needs documentation updates
- **Example notebook drift:** Examples can become stale between releases

**Impact:** User experience depends on finding right docs, outdated examples cause confusion

### ⚠️ Architecture Concerns
- **Session lifecycle complexity:** Multiple ways to end sessions, state management can be tricky
- **LLM patching at module level:** Global state, can cause issues with concurrent sessions
- **Error handling gaps:** Some edge cases in error event generation and reporting

**Impact:** Advanced use cases (concurrent sessions, cleanup) require careful handling

### ⚠️ Performance
- **Large documentation build:** 122 MB impacts build times
- **Dependency checks in CI:** Many LLM SDKs slow down pip operations
- **No caching optimization:** Session replay API calls not cached locally

**Impact:** Slower development iteration, slower CI/CD

---

## What's Next - Recommended Roadmap

### Short Term (1-2 Months) 🔄
1. **Provider Completeness**
   - [ ] Add missing providers (Bedrock, VertexAI, more local models)
   - [ ] Improve existing provider coverage (better token counting)
   - [ ] Add cost model updates for new model releases

2. **Framework Improvements**
   - [ ] Better LangChain integration (handle more chain types)
   - [ ] Llama Stack improvements (handle new event types)
   - [ ] Add examples for newer framework versions

3. **Bug Fixes & Polish**
   - [ ] Session cleanup edge cases
   - [ ] Better error messages for API failures
   - [ ] Timeout handling improvements

4. **Documentation**
   - [ ] Update all examples for v0.3.25
   - [ ] Add troubleshooting guide
   - [ ] Improve migration guide for v0.2 → v0.3 users

### Medium Term (2-4 Months) 📈
1. **Performance Optimizations**
   - [ ] Async event batching improvements
   - [ ] Reduce memory footprint for long-running sessions
   - [ ] Optimize LLM provider patching

2. **Feature Expansion**
   - [ ] Local session replay (no network required)
   - [ ] Custom event types (user-defined schemas)
   - [ ] Session export formats (JSON, Parquet, etc.)

3. **Testing & Infrastructure**
   - [ ] Expand integration tests to Python 3.10-3.11
   - [ ] Separate integration test dependencies
   - [ ] Add performance benchmarks

4. **Advanced Use Cases**
   - [ ] Better concurrent session handling
   - [ ] Session replay without API key (read-only mode)
   - [ ] Webhook support for custom handlers

### Long Term (4+ Months) 🚀
1. **Platform Features**
   - [ ] Agent evals framework improvements
   - [ ] Custom security rules
   - [ ] Advanced analytics and reporting

2. **Ecosystem Growth**
   - [ ] Community provider ecosystem
   - [ ] Third-party integrations marketplace
   - [ ] Plugin system for custom handlers

3. **Enterprise Features**
   - [ ] Self-hosted option
   - [ ] Data export and compliance tools
   - [ ] Advanced permission management

---

## Common Development Tasks

### Running Tests
```bash
# Unit tests only (Python 3.9-3.13)
pytest tests/unit

# Integration tests (Python 3.12-3.13)
pytest tests/integration --timeout=900

# All tests with coverage
pytest --cov=agentops --cov-report=html

# Specific test file
pytest tests/unit/test_session.py -v
```

### Adding a New LLM Provider

**Steps:**
1. Create `agentops/llms/providers/your_provider.py`
2. Inherit from `BaseProvider` in `agentops/llms/providers/base.py`
3. Implement required methods:
   - `patch_completions()` - Hook into completion calls
   - `unpatch()` - Remove instrumentation
   - `_parse_response()` - Extract tokens/cost
4. Add tests in `tests/unit/llms/test_your_provider.py`
5. Update `README.md` and `examples/`

**Reference:** See `agentops/llms/providers/openai.py` for detailed example

### Adding a New Framework Integration

**Steps:**
1. Create `agentops/partners/your_framework.py`
2. Implement appropriate hooks/callbacks
3. Add tests and example
4. Update documentation

**Reference:** See `agentops/partners/langchain_callback_handler.py`

### Testing Locally with Examples
```bash
# Set API keys
export AGENTOPS_API_KEY=your_key
export OPENAI_API_KEY=your_key

# Run example
python examples/openai_examples/basic_agent.py

# Check session in dashboard at https://app.agentops.ai
```

### Code Quality Checks
```bash
# Format code
ruff format agentops tests

# Lint code
ruff check agentops tests --fix

# Type check
mypy agentops

# Full pre-commit check
pre-commit run --all-files
```

---

## Key Files for Different Tasks

| Task | Key Files |
|------|-----------|
| Add LLM provider | `agentops/llms/providers/*.py`, `tests/unit/llms/` |
| Fix session issue | `agentops/session.py`, `tests/unit/test_session.py` |
| Improve framework | `agentops/partners/*.py` |
| Update API | `agentops/__init__.py`, `agentops/client.py` |
| Debug event tracking | `agentops/event.py`, `agentops/llms/tracker.py` |
| Fix LLM patching | `agentops/llms/tracker.py`, provider files |
| CI/CD issue | `.github/workflows/*.yml` |

---

## Critical Code Locations

### Client Initialization Flow
```
__init__.py:init()
  → client.py:Client.__init__()
    → config.py:Configuration
    → llms/tracker.py:patch()
```

### Event Recording Flow
```
__init__.py:record()
  → client.py:Client.record()
    → session.py:Session.record()
      → event.py:Event classes
      → http_client.py:send_events()
```

### LLM Instrumentation
```
__init__.py:init()
  → llms/tracker.py:patch()
    → llms/providers/*.py:patch_completions()
      → http_client.py:send_events() [for LLM calls]
```

---

## Known Limitations & Gotchas

1. **Global State:** Client is a singleton - be careful with tests
2. **Async Safety:** Not all integrations fully async-safe yet
3. **Concurrent Sessions:** Multiple sessions in one process can cause patching conflicts
4. **Provider Versioning:** Some LLM SDK versions have breaking changes
5. **Network Dependency:** Most features require internet connection
6. **Session Cleanup:** Must call `end_session()` or use context managers for clean state
7. **Memory Leaks:** Long-running agents can accumulate event memory without cleanup

---

## Development Workflow

### Git Branches
- **main:** Stable release branch
- **claude/add-project-documentation-***:** Feature/fix branches (must start with 'claude/')
- **Feature branches:** Should be based on latest main

### Commit Strategy
- Use semantic commit messages: `[Feat]`, `[Fix]`, `[Docs]`, `[Refactor]`, `[Test]`
- Reference related issues: "Closes #123"
- Keep commits focused and atomic

### Pull Request Process
1. Update from main: `git fetch upstream && git rebase upstream/main`
2. Run tests: `pytest tests/unit`
3. Check code quality: `ruff check --fix && ruff format`
4. Create PR with detailed description
5. Wait for CI/CD to pass
6. Get at least 1 review before merge

---

## Debugging Tips

### Enable Debug Logging
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Check Session State
```python
session = agentops.get_session()
print(f"Session ID: {session.session_id}")
print(f"Events: {len(session.event_queue)}")
print(f"Tags: {session.tags}")
```

### Verify LLM Patching
```python
# Check if providers are patched
import agentops
agentops.init(api_key="test")

# See what's instrumented
from agentops.llms import tracker
print(tracker._patched_modules)
```

### Network Issues
```python
# Check if AgentOps backend is reachable
import requests
response = requests.get("https://api.agentops.ai/health", timeout=5)
print(response.status_code)
```

---

## Performance Considerations

- **Event Batching:** Events are sent in batches, not individually
- **Async I/O:** HTTP communication is non-blocking
- **Memory:** Event queue can grow - implement periodic cleanup for long sessions
- **CPU:** Minimal overhead, most time spent in LLM calls, not instrumentation
- **Network:** One session = multiple HTTP requests, batching reduces count

---

## Version History (Selected)

| Version | Date | Major Changes |
|---------|------|---------------|
| 0.3.25 | 2025-11-16 | Improved LangChain, Gemini integration |
| 0.3.24 | 2025-11-13 | Test suite v0.4, packaging updates |
| 0.3.23 | 2025-11-10 | OpenTelemetry fixes, AG2 improvements |
| 0.3.0 | 2025-09-01 | Major API overhaul |
| 0.2.x | Prior | Legacy API |

---

## Contact & Resources

- **GitHub Issues:** https://github.com/AgentOps-AI/agentops/issues
- **Discord Community:** https://discord.gg/FagdcwwXRR
- **Documentation:** https://docs.agentops.ai
- **Dashboard:** https://app.agentops.ai
- **Website:** https://agentops.ai

---

## Notes for Future Developers

1. **Start with examples:** Look at `examples/` directory to understand common patterns
2. **Read CONTRIBUTING.md:** Has detailed setup and LLM provider addition guide
3. **Check recent PRs:** GitHub shows what the team is currently working on
4. **Understand event flow:** Most issues trace back to event handling in `session.py` and `event.py`
5. **Test thoroughly:** This is used by production systems - test edge cases carefully
6. **Document changes:** Update README and docs when adding new integrations
7. **Keep dependencies light:** Users value fast install times

---

**Document Version:** 1.0
**Created:** 2025-11-16
**Next Review:** After next major release (v0.4.0)
