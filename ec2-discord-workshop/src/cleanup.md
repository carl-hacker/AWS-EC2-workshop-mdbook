# Clean up AWS resources

Complete this chapter even if the bot did not work. Cloud resources can continue to cost money after a workshop.

1. Reattach to the screen session if one exists and stop the bot with Ctrl+C.
2. Open EC2 in the AWS Console and confirm you are in the correct region.
3. Select only your workshop instance and choose **Instance state → Terminate (delete) instance**. Confirm after checking the instance ID. Termination is permanent; save any non-secret work first.
4. Check **Volumes** for any leftover workshop EBS volume, **Elastic IPs** for any allocated workshop address, and remove those resources if no longer needed. Check for other resources you personally created, such as a dedicated security group or key pair. Do not delete shared lab resources.
5. Review the billing dashboard or ask your instructor to verify cleanup. Billing data can lag.
6. Remove the bot from the test server if no longer needed and reset or delete the application credential as appropriate. Remove local workshop key files when no longer required.

Stopping an instance is not the same as terminating it; storage and some other resources may still be billed while stopped.

## Final reflection

- Why did the bot keep running when SSH disconnected?
- Why did it need outbound connectivity but no inbound web port?
- Why is it better to keep the token outside source code?
- What would you change for a production deployment?

Congratulations on deploying your first EC2-hosted Discord bot!
