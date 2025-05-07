## 1. Change the Invoice starting sequence number
If you are migrating from another invoicing software and need your new invoices to start with a specific invoice number, follow these steps to achieve that:
1. Create a dummy invoice through the UI as you usually would - do not remove it until you get to point 5;
2. Open your Database in something like DBerver or MySQL Workbench;
3. Navigate to the invoices table;
4. Change the sequence number for the invoice you just created to be one number below, the one you wish invoices to start with;
5. Return to UI and create your new invoice - it should now have the correct starting number; and lastly
6. Now, you can remove the dummy invoice you created in point 1.
