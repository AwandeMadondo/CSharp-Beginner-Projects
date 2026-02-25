//CSharp-Beginner-Projects
//This project calculates: - Total before discount - Discount amount - VAT (15%) - Final total  Concepts practiced: - Variables - Data types - User input - //Arithmetic operations

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Awande Wholesalers, what is your name: ");
            string name = Console.ReadLine();

            Console.WriteLine("thanks, how much is the item price in rands?");
            double price = Convert.ToDouble(Console.ReadLine());

            Console.WriteLine("now, how many items you buying?");
            int numberOfitems = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("what is the discount percentage?");
            double discount = Convert.ToDouble(Console.ReadLine());

            //total before discount
            double totalbeforedis = price * numberOfitems;

            //discount amount
            double discountAmount = totalbeforedis * (discount / 100);

            //price after discount
            double totalafterdis = totalbeforedis - discountAmount;

            //VAT on discounted price
            double VAT = totalafterdis * 0.15;

            //final price
            double finalPrice = totalafterdis + VAT;

            //display
            Console.WriteLine(name + ", here is your receipt:");
            Console.WriteLine("Total before discount: R" + totalbeforedis);
            Console.WriteLine("Discount: R"+ discountAmount);
            Console.WriteLine("Total after discount: R" + totalafterdis);
            Console.WriteLine("VAT (15%): R" + VAT);
            Console.WriteLine("Final total: R" + finalPrice);


        }
    }
}
