# Library-DBMS-PROGRAM
# DBMS-project
 
create table student (stud_no int primary key, stud_name varchar(50)); 
create table membership (mem_no int primary key, stud_no int,foreign key(stud_no) references student (stud_no)); 
create table book (book_no int primary key, book_name varchar(100), author varchar(50));
create table iss_rec (iss_no int primary key, iss_date date,mem_no int not null, book_no int not null,foreign key (mem_no) references membership (mem_no), foreign key (book_no)references book (book_no));

insert into student(stud_no,stud_name) values 
     (1001, 'vinay'), 
     (1002, 'sai'), 
     (1003, 'santhosh'), 
     (1004, 'shiva'), 
     (1005, 'rohit'); 

insert into membership(mem_no,stud_no) values 
(5001,1001), 
(5002,1002), 
(5003,1003), 
(5004,1004), 
(5005,1005);

insert into book(book_no,book_name,author) values 
(101, ' Adventures of Tom Sawyer', ' Mark Twain'), 
(102, ' Mark Twain', ' Jane Austen'), 
(103, ' Animal Farm', ' George Orwell'), 
(104, ' One Hundred Years of Solitude', ' Gabriel '), 
(105, ' The Great Gatsby', ' Fitzgerald');

insert into iss_rec(iss_no,iss_date,mem_no,book_no) values 
(1, '2024-07-01', 5001, 101), 
(2, '2024-07-02', 5002, 102), 
(3, '2024-07-02', 5003, 103), 
(4, '2024-07-04', 5004, 104), 
(5, '2024-07-05', 5005, 105);

select s.stud_name, m.mem_no from student s join membership m ON s.stud_no = m.stud_no;

select i.iss_no,s.stud_name,b.book_name FROM iss_rec i join membership m on i.mem_no = 
m.mem_no join student s on m.stud_no = s.stud_no join book b on i.book_no = b.book_no WHERE 
i.iss_date = '2024-07-02';

select s.stud_no,s.stud_name from student s join membership m on s.stud_no = m.stud_no join 
iss_rec i on m.mem_no = i.mem_no join book b on i.book_no = b.book_no where b.author = 
'' Fitzgerald'';

select s.stud_no,s.stud_name,COUNT(i.iss_no) AS books_borrowed from student s join 
membership m on s.stud_no = m.stud_no join iss_rec i on m.mem_no = i.mem_no GROUP BY 
s.stud_no, s.stud_name ORDER BY s.stud_no;

select b.book_no,b.book_name,b.author from book b join iss_rec i on b.book_no = i.book_no 
WHERE i.iss_date = '2024-07-04'; 

create view daily_issues_view as select i.iss_no, i.iss_date, s.stud_name, b.book_name from iss_rec i join membership m on i.mem_no = m.mem_no join student s on m.stud_no = s.stud_no join book b on i.book_no = b.book_no WHERE i.iss_date BETWEEN '2024-07-02' AND'2024-07-04'; 
select * from daily_issues_view; 
