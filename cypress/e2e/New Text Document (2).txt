describe('Teller Dashboard Workflow', () => {
 it('should approve a pending transfer', () => {
 // Step 1: Visit demo teller dashboard (mock banking site)
 cy.visit('http://demo.testfire.net/bank/main.jsp')
 // Step 2: Navigate to transfer requests page
 cy.contains('Transfer Funds').click()
 // Step 3: Select account and enter transfer details
 cy.get('select[name="fromAccount"]').select('800001') // Savings
 cy.get('select[name="toAccount"]').select('800002') // Checking
 cy.get('input[name="amount"]').type('100')
 // Step 4: Submit transfer
 cy.get('input[type="submit"]').click()
 // Step 5: Verify confirmation message
 cy.contains('Transaction Successful').should('be.visible')
 // Step 6: Verify updated balance is displayed
 cy.contains('Balance').should('exist')
 })
})