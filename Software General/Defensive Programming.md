# Defensive Programming

## General Defenses

* Always use the default close in the switch / case statement.

      Raise an exception in the default case since it shouldn't have been reached.

* Always use the else statement in the if / else statement.

      Raise an exception in the else case since it shouldn't have been reached.

* Fail fast.

      Sometimes there is no need to continue execution of your application.

## Exception Handling

Perhaps sometimes it is better to handle exception on the level above.
Perhaps, don't use this:

        try:
            do_work()
        except IamtootiredException:
            logger.error("He is too tired!!!")
            raise
        except IamtoolazyException:
            logger.error("He is too lazy!!!")
            raise
        except IamdaydreamingException:
            logger.error("He is daydreaming!!!")
            raise

But use this:

            do_work()

## Assertive Programming

Use asserts to convey your intensions clearly.
