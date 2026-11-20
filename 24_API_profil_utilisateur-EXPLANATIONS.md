This issue creates the user API. It's an interface between different systems, here it interacts with the database through Prisma, to get information about the users.

Those information should be validated and only an authenticated user should be able to modify their own information. 

Email and Pasword should never be displayed on a public profile or be accessible through /api/users/<username>.

The frontend fetches data from the backend(username, picture) and set the Profile with it.

The Profile infos should be modifiable, and those changes should be persistent.

#### Structure

To manage this API, I created a module Users in the backend. I start works with requests so it has a file users.controller.ts:

```
import {
  Body,
  Controller,
  Get,
  Req,
  Patch,
  UseGuards,
  Query,
  Param
} from '@nestjs/common';
import { JwtAuthGuard } from '../auth/jwt-auth.guard.js';
import { 
    UpdateProfileDto,
    SearchUserQueryDto,
    PublicUserDto,
    PrivateUserDto,
    PaginateUsersDto
} from './users.dto.js';
import { UsersService } from './users.service.js';

@Controller('users')
@UseGuards(JwtAuthGuard)
export class UsersController {
    constructor(private readonly usersService: UsersService) {}

    @Get('me')
    async getMe(@Req() req: any): Promise<PrivateUserDto> {
        const userId = req.user.sub;
        return this.usersService.getMe(userId);
    }

    @Patch('me')
    async updateMe(
        @Req() req: any,
        @Body() dto: UpdateProfileDto,
    ): Promise<PrivateUserDto> {
         const userId = req.user.sub;
        return this.usersService.updateMe(userId, dto);
    }

    @Get()
    async searchUsers(@Query() query: SearchUserQueryDto): Promise<PaginateUsersDto> {
        return this.usersService.searchUsers(query);
    }

    @Get(':username')
    async getPublicProfile(@Param('username') userName: string): Promise<PublicUserDto> {
        return this.usersService.getPublicProfile(userName);
    }

}
```

We use Get to access users datas, and Patch to replace datas. The methods call the functions in users.service.ts.

I also have a users.dto.ts to list the restrain and set the format for the different fields sent back to the client. I created the classes UpdateProfileDto, SearchUserQueryDto, PublicUserDto, PrivateUserDto, PaginateUsersDto. I use thoses classes in users.service.ts.

