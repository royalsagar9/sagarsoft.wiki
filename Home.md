Welcome to the sagarsoft wiki!
create table deal_items_in
( dealer_invoice_number  varchar2(15), 
    product_code  number(5)  references products(product_code),
   dealer_items_number number(5) ,
   dealer_price number(9),
   dealer_discount  number(5,2),
   dealer_code number(5) references dealer(dealer_code),
   product_damagecount number(5)
   acepted_date  varchar2(10),
   receive_date varchar2(10)
);

create table dealer
( dealer_code number(5) primary key,
  dealer_name varchar2(50),
  dealer_address varchar2(50), 
  dealer_phone number(12)
);

create table customer
( customer_code number(5) primary key,
  customer_name varchar2(50),
  customer_address varchar2(50),
  customer_phone number(12)
);

create table products
( product_code	number(5)  primary key,
  product_name 	varchar2(100),
  product_price     number(6,2),
  discount  number(5,2),
  product_count number(5)
  );

create table store
( product_code number(5) references products(product_code),
   product_count   number(5),
  product_damagecount number(5),
  productItemAlert  number(5),
  received_date varchar2(10)
  );


create table deal_items_out
( customer_invoice_number  varchar2(15)  primary key, 
    product_code  number(5)  references products(product_code),
   customer_items_number number(5) ,
   customer_price number(9),
   customer_discount  number(5,2),
   customer_code number(5) references customer(customer_code),
   product_damagecount number(5),
   given_date  varchar2(10),
   receive_date varchar2(10)
);




alter table deal_items_in
add( 
   acepted_date  varchar2(10),
   receive_date varchar2(10)
);
