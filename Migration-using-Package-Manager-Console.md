#### 1.Model Class 파일 생성

Models 폴더 생성 -> User.cs, Note.cs 파일 생성

_/Models/User.cs_

```cs
using System.ComponentModel.DataAnnotations;

namespace AspnetNote.Models
{
    public class User
    {
        /// <summary>
        /// 사용자 번호
        /// </summary>
        [Key]   // PK 설정
        public int UserNo { get; set; }

        /// <summary>
        ///  사용자 이름
        /// </summary>
        [Required]  // Not Null 설정
        public string UserName { get; set; }

        /// <summary>
        /// 사용자 ID
        /// </summary>
        [Required]  // Not Null 설정
        public string UserId { get; set; }

        /// <summary>
        /// 사용자 비밀번호
        /// </summary>
        [Required]  // Not Null 설정
        public string UserPassword { get; set; }
    }
}
```
*****

_/Models/Note.cs_

```cs
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace AspnetNote.Models
{
    public class Note
    {
        /// <summary>
        /// 게시물 번호
        /// </summary>
        [Key]
        public int NoteNo { get; set; }

        /// <summary>
        /// 게시물 제목
        /// </summary>
        [Required]
        public string NoteTitle { get; set; }

        /// <summary>
        /// 게시물 내용
        /// </summary>
        [Required]
        public string NoteContents { get; set; }

        /// <summary>
        /// 작성자 번호
        /// </summary>
        [Required]
        public int UserNo { get; set; }

        [ForeignKey("UserNo")]
        public virtual User User { get; set; }
    }
}
```
#### 2.DbContext를 상속받는 Class 파일 생성

Data 폴더 생성 -> ~Context.cs 파일 생성

_/Data/AspnetNoteDbContext.cs_

```cs
using AspnetNote.Models;
using Microsoft.EntityFrameworkCore;

namespace AspnetNote.Data
{
    public class AspnetNoteDbContext : DbContext
    {
        public DbSet<User> Users { get; set; }
        public DbSet<Note> Notes { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(@"Server=localhost;Database=AspnetNoteDb;User Id=sa;Password=****!;");
        }
    }
}

```
#### 3.Package Manager Console 실행

View > Other Windows > Package Manager Console

<img src="https://user-images.githubusercontent.com/25132148/110053615-1aecdc00-7d9d-11eb-813d-f96f154ef808.png" width="50%" height="50%">

#### 4.add-migration + Migration명 입력: Migration Code 생성

ex) add-migration AddingUserTables _-project NetCore.Migrations_

프로젝트 지정 시 => -project + 프로젝트명

cf. 바로 직전의 Migration 삭제 시: Remove-Migration -project NetCore.Migrations

<img src="https://user-images.githubusercontent.com/25132148/110054043-bc742d80-7d9d-11eb-880c-e188caec6203.png" width="100%" height="100%">

*****
실행 완료 후 Migrations 폴더 생성됨

 - ~ContextModelSnapShot.cs: add-migration ~ 최초 실행 시 한번만 생성되며, 추후 해당 명령어 실행 시마다 업데이트 되는 파일

<img src="https://user-images.githubusercontent.com/25132148/110054163-f2b1ad00-7d9d-11eb-8337-f37ddd2df0a8.png" width="40%" height="40%">

#### 5.update-database :생성된 Migration Code를 사용하여 DB Table 생성

ex) update-database _-project NetCore.Migrations_

<img src="https://user-images.githubusercontent.com/25132148/110054397-5b008e80-7d9e-11eb-87eb-21966bbdf4a1.png" width="100%" height="100%">

<img src="https://user-images.githubusercontent.com/25132148/110054789-15909100-7d9f-11eb-83d0-b091d28c02a2.png" width="50%" height="50%">
