# IPTVBoss Pro Settings and Account Access

Open **Settings** → **IPTVBoss Pro Settings** to activate or review Pro access.

See [Free vs Pro](../getting-started/free-vs-pro.md) for the current limits and feature comparison.

## Activate or refresh access

1. Open **Settings**.
2. Select **IPTVBoss Pro Settings**.
3. Enter your **License Code** and select **Activate License**.
4. Wait for **Activating and verifying license…** to finish. You can select **Cancel** to stop waiting while the check is in progress.
5. Review **License Information** and confirm that the expected Pro menu items are unlocked. IPTVBoss saves the new credentials only after verification succeeds.

### Troubleshoot license verification

In **3.12.37 and later**, check the reason shown under **Unable to verify license** before entering your code again.

| Message or symptom | Next step |
| --- | --- |
| License or activation token rejected | Confirm the license code and subscription status, then activate again. |
| Connection failed or timed out | Check network access to `authentication.iptvboss.pro` and retry. |
| Hostname could not be resolved | Check your DNS settings and retry. |
| Certificate could not be verified | Check the system date and time. If correct, contact your network administrator. |
| License service unavailable | Retry later. |
| Unexpected response | Contact [support](../support.md). Omit license codes and tokens from screenshots and logs. |

!!! note
    [Free vs Pro](../getting-started/free-vs-pro.md) is the guide's only numeric entitlement table. The limits shown in **IPTVBoss Pro Settings** for the signed-in account remain authoritative.
