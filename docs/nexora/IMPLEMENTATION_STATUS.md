# NEXORA AI adaptation status

Working branch: `nexora-ai/initial-adaptation`

## Prepared on GitHub

- NEXORA AI plan and declared 22-specialist roster.
- NEXORA AI browser title, description, and sidebar label.
- NEXORA AI desktop and Android product/window metadata.
- NEXORA AI phone-access architecture notes.
- GitHub and UNITARY least-privilege / approval policy.
- Original `main` branch has not been changed by this adaptation work.

## Not yet implemented or verified

- NEXUS runtime routing and supervision.
- Automatic creation/provisioning of the 22 specialists through the existing agent manager.
- Mapping of each specialist to supported runtime agent types, tools, and model settings.
- NEXUS approval enforcement in every relevant execution path.
- Android native app rebuild and final launcher/icon branding.
- GitHub integration runtime permissions and repository operations.
- UNITARY integration using a restricted test identity.
- Full desktop, Android, and remote-phone build/test verification.

## PC verification still required

1. Confirm the local Ollama model is present and answers.
2. Pull the adaptation branch on the PC and inspect the changes.
3. Run the frontend production build and test suite.
4. Run the Python test suite.
5. Start the desktop service and verify the agent manager.
6. Implement and test NEXUS runtime coordination and specialist provisioning.
7. Build the Android package and verify the phone pairing flow.
8. Review security boundaries before any UNITARY connection or production action.

A configuration roster is not proof that 22 live agents have been provisioned. Do not describe the workforce as operational until the runtime tests pass.
