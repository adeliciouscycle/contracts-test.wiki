This is a **test contract** to test some _ideas_ about how I could use GitHub to automate and manage production of contracts, and manage technical changes amongst multiple similar contracts which differ in key areas.

Issues discovered so far are:

1. Forking doesn't work on your own repos.
2. Keeping a fork synced with the source requires command line skillz; this is not ideal for wider adoption in a legal organisation
1. The branching system doesn't seem designed to cope with multiple similar versions; it seems based on an assumption that there will always be a master and everything will ultimately be synced back to one master.
9. How would you create something sensible to customise the contract for each counterparty, with private details? Is it possible to store final/signed contracts, fully negotiated with the counterparty, on Git - even if this is just in text form for the parties' reference? That seems super difficult and not what the system's designed for. One idea: ["Create a non-public branch for each client and fill in the details: names, rates, specific terms"](https://github.com/danielbeardsley/service_contracts). But that would very quickly become cumbersome if you have above about 5 contracts to create/store.
11. Is there any sensible way to use the cryptographic hash that Git generates for particular versions to simplify the execution/signing process? Would it be feasible to execute a contract using a simple signature sheet that identified the parties and said 'The parties agree to the terms of the contract 'contract.md' hosted at https://github.com/thought-criminal/contracts-test/blob/master/intriguing-contract.md with commit checksum 69ef908953394fbd4bf8b5cc0ab656563070b1ef as modified on [DATE].' The rules will differ depending on jurisdiction. And there are practical issues - what if GitHub were to become insolvent, or the party controlling a particular GitHub account who was party to the contract decided to delete the contract itself, because it no longer wished to be bound by it and wanted to frustrate a legal process initiated by the other side? It might be possible to side-step those issues by using escrow (perhaps an integration with DocuSign or similar?), or by each party keeping a Zip of the contract and signature page. 
5. [Markdown is not very specific](https://github.com/seriesseed/equity/issues/24) when it comes to marking 
 * subparagraphs (particularly nested subparagraphs in complex numbered lists, where the hierarchy between indentation/numbering levels is key to the meaning of the contract). It may be that there are good ways to do this, but I haven't found them yet.
 * schedules and exhibits (i.e. in longer documents, how do you identify hierarchy between sections - e.g. whether a [schedule underneath an exhibit](https://github.com/seriesseed/equity/blob/master/Series%20Seed%20-%20Preferred%20Stock%20Investment%20Agreement.md) is is a schedule to the exhibit, or a schedule to the main document) 
 * cross-references in long, complex documents. Word is better for this. One way forward is simplification of the underlying agreement - but that's not always possible.

7. There [seem to be](https://github.com/seriesseed/equity/issues/24) issues exporting contracts drafted on GitHub into a format that's suitable for printing and archiving - inconsistent Word styles, difficulty of exporting to PDF, etc. 

Other people using GitHub for contracts are:

2. https://github.com/seriesseed/equity (Probably the most developed/useful)
1. https://github.com/twitter/innovators-patent-agreement
6. https://github.com/danielbeardsley/service_contracts


Useful/relevant articles are:

1. [Your Startup’s Legal Docs: Now on GitHub](https://www.wired.com/2013/03/series-seed/)
1. [From Client to Colleague: Why lawyers should become more like coders
](http://www.legal500.com/assets/pages/gc/summer-2015/business-thinking-github.html#sthash.rLUSKk9V.Dz675AOX.dpbs)
1. Twitter's Innovator Patent Agreement: [Wired](https://www.wired.com/2013/02/twitters-ingenious-solution-to-the-patent-problem-let-inventors-control-the-patents/), [Twitter blog](https://blog.twitter.com/2012/introducing-the-innovator-s-patent-agreement) 


On changing markdown to docx for execution:
1. https://github.com/seriesseed/equity/issues/24 - from which: https://github.com/CommonForm/commonform-docx
2. References to Pandoc in https://github.com/seriesseed/equity/issues/24
