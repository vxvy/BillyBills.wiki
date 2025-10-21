Welcome to the BillyBills wiki!

***

About Spring Batch:
batch Job is an entity that encapsulates an entire batch process

***


Utility commands:

git pull origin main --no-rebase --allow-unrelated-histories allowed to mix local and remote auto-generated files

***

About jobs:

The responsibility of the Job implementation to report its status to the JobRepository.

* The batch Job status indicates the status of the execution.

* If the Job is running the batch status is BatchStatus.STARTED. If it fails, it's BatchStatus.FAILED, and if it finishes successfully, it's BatchStatus.COMPLETED.



