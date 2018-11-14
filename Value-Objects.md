# Value Objects

A Value Object (a Value) represents a descriptive aspect of a domain, with no conceptual identity. Value Objets are intended to represent design elements in which we only care about what they are. Value Objects typically share at least one of three characteristics. 

## Measurable
Value Objects can be used to represent measurements. Examples of these are temperature, length, and height.

## Quantitative
Value Objects can often represent quantities. Examples of these include the number of posts a user has made, and the amount of money a customer has in his or her account balance.

## Descriptie
Value Objects can be used to describe other elements of our design. Examples of this would include a Name value object that describes a user. 


# Defining Value Objects

In Spheracle, we define a Value Object by subclassing ```Spheracle\Domain\Value```. For this example, let us create a Value Object to represent a user's account balance.

``` php
<?php
use Spheracle\Domain\Value;

class Balance extends Value
{
     //
}
?>

```

For this example, we will assume that a user's balance consists of an amount (a float) and a currency (which we will be representing as a string). 

``` php
<?php
use Spheracle\Domain\Value;
use Spheracle\Exceptions\IllegalArgumentException;

class Balance extends Value
{
     private $currency;
     private $balance;

     public function __construct(float $theBal, string $theCurrency)
     {
          if (($theBal < 0.0) || ($theCurrency != 'usd'))
          {
               throw new IllegalArgumentException();
          }

          $this->currency = $theCurrency;
          $this->balance = $theBal;
     }
}
?>

```

As you an see, we follow the "Always Correct" principle that was discussed in an earlier section by validating the properties of our Balance value object in the constructor. In this case, we want to ensure that our user's balance is no lower than 0.0 and that our currency is always the United States Dollar. If any of these conditions are not met, we throw an IllegalArgumentException, which is pre-defined with the Spheracle library.


# The ValueInterface
Since we are subclassing ```Spheracle\Domain\Value```, we are required to conform to the contract defined in ```Spheracle\Domain\ValueInterface```. This interface consists of the following methods

* ```public function equals($target): bool```: determines if $target is equal to the Value Object

So, let us go ahead and define that method. 

``` php
<?php
use Spheracle\Domain\Value;
use Spheracle\Exceptions\IllegalArgumentException;

class Balance extends Value
{
     private $currency;
     private $balance;

     public function __construct(float $theBal, string $theCurrency)
     {
          if (($theBal < 0.0) || ($theCurrency != 'usd'))
          {
               throw new IllegalArgumentException();
          }

          $this->currency = $theCurrency;
          $this->balance = $theBal;
     }


     public function equals($target): bool
     {
          $status = false;
     
          if ($target instanceof self)
          {
               $status = (($this->balance() === $target->balance()) && ($this->currency() === $target->currency()));
          }    

          return $status;
     }
}
?>

```
Here, we defined that $target is equal to our value object if (1) $target is an instance of our Balance class, (2) $target's balance is equal to our own balance, and (3) $target's currency is equal to our own currency. In all other cases, the two are not equal. 

In this last example, we referenced two getter methods. So, let us define them before we wrap up our discussion of Value Objects. 


``` php
<?php
use Spheracle\Domain\Value;
use Spheracle\Exceptions\IllegalArgumentException;

class Balance extends Value
{
     private $currency;
     private $balance;

     public function __construct(float $theBal, string $theCurrency)
     {
          if (($theBal < 0.0) || ($theCurrency != 'usd'))
          {
               throw new IllegalArgumentException();
          }

          $this->currency = $theCurrency;
          $this->balance = $theBal;
     }


     public function equals($target): bool
     {
          $status = false;
     
          if ($target instanceof self)
          {
               $status = (($this->balance() === $target->balance()) && ($this->currency() === $target->currency()));
          }    

          return $status;
     }

     public function balance(): float
     {
          return $this->balance;
     }


     public function currency(): string
     {
          return $this->currency;
     }
}
?>

```

As we wrap up our Balance class, you may notice that we did not declare any mutators or setters. This is intentional. It is a good practice to keep Value Objects immutable. When we need to update the properties of Value Objects, usually within our Entities or Aggregates, it is a good practice to instead replace the current instance of the Value Object with a new one that contains the updated properties.

# Summary
This concludes our discussion about Value Objects in Spheracle. 