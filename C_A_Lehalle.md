# Machine Learning and Optimal Trading

**Professor: Charles Albert Lehalle**

The slides and some other documents of the course can be found [here](https://github.com/lu-kong/Personalwiki/tree/main/Charles-Albert%20LeHalle) \
There is also the original [link](https://docs.google.com/document/d/1UlAvV-RCOdqacmqKbL464mLm4D7D7WZzeGwSeO4Mtbo/edit) for the course program(if it still works).

## Seance 0

### Intermediation of Risks 
* Suppose yourself as an investment bank, and you sell a structured product or a derivative to clients
* We hope that our clients in all will flatten the risk so we will not begin to hedge the risk until  we have collected all our positions.
* Of course you will not succeed in netting 100% of the risk, hence `you have to hedge the remaining book`, in the markets (we hope they use optimal trading algorithms –i.e. continuous trading– to do this).
* **attention**: But one step further: if you succeed into hedging continuously on markets (without liquidity, i.e. market impact, issues), it just means someone has the opposite risk in the market and hedges it on its side: you should / could find it and net both positions (think about the crucial role of CCP here).
* In this case (hypotheses), the market price will not change since someone else always want to trade the opposite risk. This is kind of perfect hedge. While, if we have to impact the market price to realize the hedging price, that means we are not on the exact direction of our true risk.
* Two good (but stylized) examples in the literature are [Stoikov and Saglam, 2009] and
[Carmona and Webster, 2012].

### A Modern Organization For an Intermediary
* `Net all your books` , maintain two opposite positions is costly and risky,
* If you can’t it may be because you do not communicate enough internally, hence `be ready to hedge on the market`,
* But `before try to match your small metaorders` : send them to an internal place and cross them as much as possible;
* You will have synchronization issues (at the level of these metaorders, no reason to be synchronized), ask your traders to `implement facilitation-like market making` schemes inside the bank.
* The remaining quantity has to be sent to markets as smoothly as possible, but it does not mean you will have no impact. `Who is your counterpart in the market` should be an obsession: if you trade a one way risk, you will pay for this in the future.